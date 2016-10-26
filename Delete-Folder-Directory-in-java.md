	public void delete_folder(String path) {

		try {
			File folder_root_del = new File(path);
			File[] listOfFiles_root_check_del = folder_root_del.listFiles();
			if (listOfFiles_root_check_del != null) {
				for (int i = 0; i < listOfFiles_root_check_del.length; i++) {
					if (listOfFiles_root_check_del[i].isFile()) {
						File file = new File(path + "\\"
								+ listOfFiles_root_check_del[i].getName());
						file.delete();
					}
					if (listOfFiles_root_check_del[i].isDirectory()) {
						delete_folder(listOfFiles_root_check_del[i].toString());
					}
				}
			}
		} finally {

		}

	}