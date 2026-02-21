# Scheduling Control Directives

![](../../../../HxScheduler.bmp)

Control directives are used to control the scheduler.

```csharp
control_line :
    schedulerprompt '=' number ';'
```

| Directive | Description |
| --- | --- |
| schedulerprompt = number | Controls the dialog box prompting a security warning message before scheduling starts. The number must be one of { 0, 1, 2 }.  The control directive is ignored in all input files except the one supplied to the Executor via IHxExecute::SetInput().     | Value | Description | | 0 | A warning is displayed before scheduling starts (at edit and run time; default). | | 1 | A warning is displayed before scheduling starts in HxRun, if the simulation flag is switched off (at run time only, no warning at edit time). | | 2 | No warning is be displayed before scheduling starts (neither at edit nor at run time). | |