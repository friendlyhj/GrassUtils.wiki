# Logger

Logger is the internal script GrassUtils uses to print logs.

Use `import scripts.grassUtils.Logger;` to import in CrT scripts.

Use `import scripts.grassUtils.LoggerCot as Logger;` to import in CoT scripts.

## Get ID
`Logger.LOGGER_ID`, returns `"[grassUtils] "`

## Print log

```zenscript
Logger.sendInfo("info"); // Print an INFO message      [GrassUtils] info
Logger.sendWarning("warn"); // Print a WARNING message      [GrassUtils] warn
Logger.sendError("error"); // Print an ERROR message      [GrassUtils] error
```