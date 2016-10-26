	public void File_Format_Converter(String filepath, String convertion_format) {
		try {
			String[] path = filepath.split("\\.[^\\.]*$");
			if (convertion_format.equalsIgnoreCase("zip")) {
				/* if (path[path.length - 1].equalsIgnoreCase("docx")) */{
					File oldfile = new File(filepath);
					File newfile = new File(path[0] + ".zip");
					if (oldfile.renameTo(newfile)) {
						/* System.out.println("Renamed to zip Format"); */
					} else {
						/* System.out.println("Rename failed"); */
					}
				}
			}
			if (convertion_format.equalsIgnoreCase("docx")) {
				/* if (path[path.length - 1].equalsIgnoreCase("docx")) */{
					File oldfile = new File(path[0] + ".zip");
					File newfile = new File(path[0] + ".docx");
					if (oldfile.renameTo(newfile)) {
						/* System.out.println("Renamed to docx Format"); */
					} else {
						/* System.out.println("Rename failed"); */
					}
				}
			}
		} finally {

		}
	}