Write text into File using java

`public void write_Error(String error_content) throws Exception {`
		`String error_File = FilePaths.getFilePath(FilePaths.MEETING_ERRORS);`
		`File file = null;`
		`FileOutputStream outputStream = null;`
		`OutputStreamWriter streamWriter = null;`
		`try {`
			`file = new File(error_File);`
			`if (!file.exists()) {`
				`file.createNewFile();`
			`}`
			`outputStream = new FileOutputStream(file, false);`
			`streamWriter = new OutputStreamWriter(outputStream, "UTF-8");`

			`streamWriter.write(error_content);`
		`} finally {`
			`if (streamWriter != null) {`
				`streamWriter.close();`
				`streamWriter = null;`
			`}`
			`if (outputStream != null) {`
				`outputStream.close();`
				`outputStream = null;`
			`}`
			`file = null;`
			`error_File = null;`
			`error_content = null;`
		`}`

	`}`
