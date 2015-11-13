_**Questions?**_ Ask the [Logback User mailing list](http://logback.qos.ch/mailinglist.html).

I tried to configuration programaticly for split log files when reached max size but it doesnt work.I need to help.I hope someone help me

   ` String path = External.Path.Logs + "/trace/";`

  `RollingFileAppender<ILoggingEvent> rollingFileAppender = newRollingFileAppender<ILoggingEvent>();`
		`rollingFileAppender.setLazy(true);`
		`rollingFileAppender.setAppend(true);`
		`rollingFileAppender.setContext(context);`
		`rollingFileAppender.setFile(path + "tracenew.txt");`

		`SizeBasedTriggeringPolicy<ILoggingEvent> trigPolicy = new SizeBasedTriggeringPolicy<ILoggingEvent>();`
		`trigPolicy.setMaxFileSize("5KB");`
		`trigPolicy.setContext(context);`
		`trigPolicy.start();`

		`FixedWindowRollingPolicy rollingPolicy = new FixedWindowRollingPolicy();`
		`rollingPolicy.setContext(context);`
		`rollingPolicy.setParent(rollingFileAppender);`
		`rollingPolicy.setFileNamePattern(path + "tracenew.%i.txt");`
		`rollingPolicy.start();`

		`rollingFileAppender.setTriggeringPolicy(trigPolicy);`
		`rollingFileAppender.setRollingPolicy(rollingPolicy);`

		`PatternLayoutEncoder encoder = new PatternLayoutEncoder();`
		`encoder.setPattern("%d{dd/MM/yyyy HH:mm:ss.SSS} %logger{35} - %msg%n");`
		`encoder.setContext(context);`
		`encoder.start();`

		`rollingFileAppender.setEncoder(encoder);`
		`rollingFileAppender.start();`

		`ch.qos.logback.classic.Logger root = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger(Logger.ROOT_LOGGER_NAME);`
		`root.addAppender(rollingFileAppender);`

		`StatusPrinter.print(context);`