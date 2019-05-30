PH App service, under config, grab PuzzleServerSQLConectionString, hit edit, copy out entire value
Go to appsetting.Development.json, paste over local change, hit F5, then revert the local file
	DO NOT COMMIT THIS
Note: DB first is less likely to break the site (since it's usually adding columns)