In these readings we learned how to read the file system and learned a bit about asynchronous behavior in Javascript. It can be very difficult to control asynchronous behavior, but thankfully there are ways to control your code. You can use callback, promises, and async await in order to make sure your functions are running in the appropriate order. 

Another thing we learned is how to read and write to the file system. This functionality is incredibly interesting and can be truly helpful when needing to edit the contents of a file or simply read the contents of a file. You can also do a tremendous amount with the fs module provided by node. Here are some examples of reading the file system: 

```
fs.readFile(`${sourceFile}`, (err, data) => {
  if (err) throw err;
  let randomVal = Math.random();
  console.log(data.toString());

  fs.writeFile('./files/test.txt', randomVal, err => {
    if (err) throw err;
    fs.readFile('./files/test.txt', (err, data) => {
      if (err) throw err;
      console.log(data.toString());
    });
  });
});
``` 