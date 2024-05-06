# Controller
### ProcessController
```
package com.poem.process.demo.controller;

import com.poem.process.demo.dto.ProcessDetailDto;
import com.poem.process.demo.dto.ProcessDto;
import com.poem.process.demo.dto.UpdateProcess;
import com.poem.process.demo.entity.Process;
import com.poem.process.demo.dto.CreateProcess;
import com.poem.process.demo.service.ProcessService;
import io.swagger.v3.oas.annotations.parameters.RequestBody;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.*;

import java.util.Arrays;
import java.util.List;

@Slf4j
@RestController
@RequiredArgsConstructor
public class ProcessController {

    private final ProcessService processService;

    @GetMapping("/processes")
    public List<ProcessDto> getAllProcesses() {
        log.info("GET /processes");

        return processService.getAllProcesses();
    }

    @GetMapping("/process/name/{processName}")
    public ProcessDetailDto getProcessByName(
            @PathVariable String processName)
    {
        log.info("GET /process/name/" + processName);
        return processService.getProcessByName(processName);
    }

    @PostMapping("/process")
    public CreateProcess.Response createProcess(
            @Valid @RequestBody CreateProcess.Request request)
    {
        log.info("POST /process (request)" + request);
        return processService.createProcess(request);
    }

    @PatchMapping("/process/name/{processName}")
    public ProcessDetailDto updateProcessByName(
            @PathVariable String processName,
            @Valid @RequestBody UpdateProcess.Request request)
    {
        log.info("PATCH /process/name/" + processName);
        return processService.updateProcess(processName, request);
    }

    @DeleteMapping("/process/name/{processName}")
    public ProcessDetailDto deleteProcess(
            @PathVariable String processName)
    {
        log.info("DELETE /process/name/" + processName);
        return processService.deleteProcess(processName);
    }
}
```

---
# Dto
### ProcessDto
```
package com.poem.process.demo.dto;

import com.poem.process.demo.code.StatusCode;
import com.poem.process.demo.entity.Process;
import com.poem.process.demo.type.ProcessType;
import lombok.*;

@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class ProcessDto {

    private ProcessType processType;
    private String processName;
    private Integer processLevel;
    private StatusCode statusCode;

    public static ProcessDto fromEntity(Process process) {
        return ProcessDto.builder()
                .processType(process.getProcessType())
                .processName(process.getProcessName())
                .processLevel(process.getProcessLevel())
                //.statusCode(process.getStatusCode())
                .build();
    }

}
```
### CreateProcess 
```
package com.poem.process.demo.dto;


import com.poem.process.demo.code.StatusCode;
import com.poem.process.demo.entity.Process;
import com.poem.process.demo.type.ProcessType;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;
import lombok.*;

import java.time.LocalDateTime;

public class CreateProcess {

    @Getter
    @Setter
    @AllArgsConstructor
    @NoArgsConstructor
    @Builder
    public static class Request {
        @NotNull
        private ProcessType processType;
        @NotNull
        private String processName;
        @Min(1)
        @Max(7)
        private Integer processLevel;
    }

    @Getter
    @Setter
    @AllArgsConstructor
    @NoArgsConstructor
    @Builder
    public static class Response {
        private ProcessType processType;
        private String processName;
        private Integer processLevel;
        private LocalDateTime createTime;
        private LocalDateTime updateTime;

        public static Response fromEntity(Process process) {
            return Response.builder()
                    .processType(process.getProcessType())
                    .processName(process.getProcessName())
                    .processLevel(process.getProcessLevel())
                    .build();
        }
    }
}
```
### UpdateProcess
```
package com.poem.process.demo.dto;


import com.poem.process.demo.entity.Process;
import com.poem.process.demo.type.ProcessType;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;
import lombok.*;

import java.time.LocalDateTime;

public class UpdateProcess {

    @Getter
    @Setter
    @AllArgsConstructor
    @NoArgsConstructor
    @Builder
    public static class Request {
        private ProcessType processType;
        @NotNull
        private String processName;

        /* Can not update
        @Min(1)
        @Max(7)
        private Integer processLevel;
         */
    }

    @Getter
    @Setter
    @AllArgsConstructor
    @NoArgsConstructor
    @Builder
    public static class Response {
        private ProcessType processType;
        private String processName;
        private Integer processLevel;
        private LocalDateTime createTime;
        private LocalDateTime updateTime;

        public static Response fromEntity(Process process) {
            return Response.builder()
                    .processType(process.getProcessType())
                    .processName(process.getProcessName())
                    .processLevel(process.getProcessLevel())
                    .build();
        }
    }
}
```

---
# Entity
### Process
```
package com.poem.process.demo.entity;

import com.poem.process.demo.code.StatusCode;
import com.poem.process.demo.type.ProcessType;
import jakarta.persistence.*;
import lombok.*;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.LocalDateTime;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Process {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    protected Long id;

    @Enumerated(EnumType.STRING)
    private ProcessType processType;

    @Column(nullable = false, unique = true)
    private String processName;

    private Integer processLevel;

    @ManyToOne
    @JoinColumn
    private UserInfo createUser;

    @CreatedDate
    private LocalDateTime createTime;

    @LastModifiedDate
    private LocalDateTime updateTime;

    private LocalDateTime endTime;

    /*
    @Enumerated(EnumType.STRING)
    private StatusCode statusCode;
     */
}
```
### Scenario
```
package com.poem.process.demo.entity;

import jakarta.persistence.*;
import lombok.*;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.LocalDateTime;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Scenario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    protected Long id;

    private String name;

    @ManyToOne
    @JoinColumn
    private UserInfo createUser;

    @CreatedDate
    private LocalDateTime createTime;

    @ManyToOne
    @JoinColumn
    private Process parentProcess;
}
```
---
# Exception
### ProcessException
```
package com.poem.process.demo.exception;

import lombok.Getter;

@Getter
public class ProcessException extends RuntimeException {
    private final ProcessErrorCode processErrorCode;
    private final String message;

    public ProcessException(ProcessErrorCode errorCode) {
        super(errorCode.getMessage());
        this.processErrorCode = errorCode;
        this.message = errorCode.getMessage();
    }

    public ProcessException(ProcessErrorCode errorCode, String message) {
        super(errorCode.getMessage());
        this.processErrorCode = errorCode;
        this.message = message;
    }

}
```
### ProcessErrorCode
```
package com.poem.process.demo.exception;

import lombok.AllArgsConstructor;
import lombok.Getter;

@Getter
@AllArgsConstructor
public enum ProcessErrorCode {
    NO_PROCESS("Cannot find process."),
    DUPLICATED_PROCESS_NAME("Duplicated process name."),
    START_PROCESS_CAN_NOT_CREATE("Start process can not be created."),
    END_PROCESS_CAN_NOT_CREATE("End process can not be createed.");

    private final String message;
}
```
---
# Repository 
### ProcessRepository
```
package com.poem.process.demo.repository;

import com.poem.process.demo.code.StatusCode;
import com.poem.process.demo.entity.Process;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface ProcessRepository extends JpaRepository<Process, Long> {
    Optional<Process> findByProcessName(String processName);

    //List<Process> findProcessByStatusCodeEquals(StatusCode statusCode);
}
```
---
# Service
### ProcessService
```
package com.poem.process.demo.service;

import com.poem.process.demo.code.StatusCode;
import com.poem.process.demo.dto.CreateProcess;
import com.poem.process.demo.dto.ProcessDetailDto;
import com.poem.process.demo.dto.ProcessDto;
import com.poem.process.demo.dto.UpdateProcess;
import com.poem.process.demo.entity.Process;
import com.poem.process.demo.exception.ProcessErrorCode;
import com.poem.process.demo.exception.ProcessException;
import com.poem.process.demo.repository.ProcessRepository;
import com.poem.process.demo.type.ProcessType;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Collections;
import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

import static com.poem.process.demo.exception.ProcessErrorCode.*;

@Slf4j
@Service
@RequiredArgsConstructor
public class ProcessService {
    private final ProcessRepository processRepository;

    public List<ProcessDto> getAllProcesses() {
        return processRepository.findAll()
                .stream().map(ProcessDto::fromEntity)
                .collect(Collectors.toList());
        /*
        return processRepository.findProcessByStatusCodeEquals(StatusCode.AVAIL)
                .stream().map(ProcessDto::fromEntity)
                .collect(Collectors.toList());
         */
    }

    public ProcessDetailDto getProcessByName(String processName) {
        return processRepository.findByProcessName(processName)
                .map(ProcessDetailDto::fromEntity)
                .orElseThrow(() -> new ProcessException(NO_PROCESS));
    }

    @Transactional
    public CreateProcess.Response createProcess(CreateProcess.Request request) {
        validateProcessIsNew(request.getProcessName());
        validateProcessType(request.getProcessType());

        Process process = Process.builder()
                .processType(request.getProcessType())
                .processName(request.getProcessName())
                .processLevel(request.getProcessLevel())
                //.statusCode(StatusCode.AVAIL)
                .build();

        processRepository.save(process);
        return CreateProcess.Response.fromEntity(process);
    }

    @Transactional
    public ProcessDetailDto updateProcess(String processName, UpdateProcess.Request request) {
        validateProcessExists(processName);
        validateProcessType(request.getProcessType());

        Process process = processRepository.findByProcessName(processName)
                .orElseThrow(() -> new ProcessException(NO_PROCESS));

        process.setProcessType(request.getProcessType());
        return ProcessDetailDto.fromEntity(process);
    }

    @Transactional
    public ProcessDetailDto deleteProcess(String processName) {
        validateProcessExists(processName);

        Process process = processRepository.findByProcessName(processName)
                .orElseThrow(() -> new ProcessException(NO_PROCESS));

        //process.setStatusCode(StatusCode.EXPIRED);
        return ProcessDetailDto.fromEntity(process);
    }

    // Business Validation
    private void validateProcessIsNew(String processName) {
        processRepository.findByProcessName(processName)
                .ifPresent((process -> {
                    throw new ProcessException(DUPLICATED_PROCESS_NAME);
                }));
    }

    private void validateProcessExists(String processName) {
        processRepository.findByProcessName(processName)
                .orElseThrow(() -> new ProcessException(NO_PROCESS));
    }

    private static void validateProcessType(ProcessType processType) {
        if (processType == ProcessType.START) {
            throw new ProcessException(START_PROCESS_CAN_NOT_CREATE);
        }
        if (processType == ProcessType.END) {
            throw new ProcessException(END_PROCESS_CAN_NOT_CREATE);
        }
    }
}
```
---
# Type
### ProcessType
```
package com.poem.process.demo.type;

import lombok.AllArgsConstructor;
import lombok.Getter;

@Getter
@AllArgsConstructor
public enum ProcessType {

    START("START", "Start Type"),
    END("END", "End Type"),
    API("API", "API Type")
    ;

    private final String name;
    private final String description;
}
```