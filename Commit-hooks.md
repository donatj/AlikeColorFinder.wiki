Useful hook:

place as pre-commit in .git/hooks

```bash
#!/bin/sh
#
# Finds files the violate the 'alike' application before you commit.

allFiles=`find application -name '*.scss'`;

buffer="";
for file in $allFiles
do
	content=`git show ":$file"`;
	buffer="$buffer\n\n$content\n\n";
done

echo "$buffer" | /usr/bin/env php vendor/bin/alike --tolerance 1 $files;
status=$?;

exec 1>&2

if [ $status -eq 0 ]; then
	exit 0;
else
	echo "Fix this before you may commit";
	exit 1;
fi
```