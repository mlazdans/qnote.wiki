Sometimes add-on get's out of date quickly and usually bumping strict_max_version is enough. Thanks @[kwlorenz](https://github.com/mlazdans/qnote/issues/111#issuecomment-4743562629)

1. Download QNote Extension to your desktop
2. Rename QNote.xpi to QNote.zip
3. Decompress QNote.zip
4. Open "manifest.json" in decompressed root
5. Edit string "strict_max_version" to "strict_max_version": "155.*"
6. Save and compress files to zip and rename to xpi
7. Manual import extension.