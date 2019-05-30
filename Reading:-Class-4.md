In this rounds readings we learned how to work with buffers. These can be very useful in adding data to files through nodes fs module, as well as getting and modifying data. Essentially, buffers take data and convert them into their hex values. This means ultimately you are working with a much more organized bit of data. You can work with buffers like so: 

```
// this function creates a buffer
let createBuffer = (array) => {
  // Buffer b
  return new Promise((resolve, reject) => {
    // Instantiate an empty buffer
    let data = Buffer.from('');
    
    // For each item in the array, concatenate the empty buffer with item buffers.
    array.forEach(item => {
      // Buffer a
      data = Buffer.concat([data, Buffer.from(item)]);
    });
    // resolve the buffer
    resolve(data);
  });
};
```
You can write buffer data to files like so:

```
// This function writes to a file
let writeFile = bitFile => {
  return new Promise((resolve, reject) => {
    // use the fs module to write to the file loop.js the bitFile which is buffer data.
    fs.writeFile('./files/loop.js', bitFile, (err) => {
      if (err) reject(err);
    });
  });
};
```
