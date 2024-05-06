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