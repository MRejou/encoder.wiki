encoder.exe is a free command line tool for Windows allowing converting text files encoding.

Small job but simple job !

Usage : encoder [options]... files

Options :
 -s [number or name] : specifies source encoding, default is UTF-8
 -d [number or name] : specifies destination encoding, default is UTF-8
 -r [directory path] : directory to copy files to, if unspecified source files a
re simply replaced
 -e : lists available encodings

Examples :

Converts two files from UTF-7 to UTF-8 :
 encoder -s UTF-7 file1.txt file2.txt

Converts a file from UTF-7 to UTF-8 placing new file in C:\Temp:
 encoder -s UTF-7 -r C:\Temp file.txt

Converts a file from ANSI Latin 1 (french) to UTF-7 :
 encoder -s 1252 -d UTF-7 file.txt
