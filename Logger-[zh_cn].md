# Logger

Logger为GrassUtils的内置发日志的脚本。

CrT加载的脚本可用`import scripts.grassUtils.Logger;`导入。

CoT加载的脚本可用`import scripts.grassUtils.LoggerCot as Logger;`导入。

## 获取ID
`Logger.LOGGER_ID`，返回`"[grassUtils] "`

## 打印日志

```zenscript
Logger.sendInfo("info"); // 打印INFO [GrassUtils] info
Logger.sendWarning("warn"); // 打印WARNING [GrassUtils] warn
Logger.sendError("error"); // 打印ERROR [GrassUtils] error
```