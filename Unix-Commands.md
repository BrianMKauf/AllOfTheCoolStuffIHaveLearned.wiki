# MV (move)

##### Move the contents from a subdirectory to the current directory:
```
mv subFolder/* .
```

##### If you need to move files like `.git` do:
```
`mv subFolder/* subFolder/.* .
```

# Unzip
##### To unzip a file:
```
unzip zipFile -d destinationDirectory
```

# Processes
##### List processes
```
ps aux
```
##### Kill processes
```
kill -15 <pid>
```
##### Kill processes with name
```
pkill -15 -f spring
```


# Weird Quirks
##### If you have files with spaces, you can reference them by escaping the space. For example, to reference the file `My Space File.txt` you can:
```
My\ Space\ File.txt
```

You can also escape `(` with `\(`
