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