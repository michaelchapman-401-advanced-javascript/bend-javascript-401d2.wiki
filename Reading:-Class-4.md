In this rounds readings we learned how to work with buffers. These can be very useful in adding data to files through nodes fs module, as well as getting and modifying data. Essentially, buffers take data and convert them into their hex values. This means ultimately you are working with a much more organized bit of data. You can work with buffers like so: 

```
let createBuffer = (array) => {
  // Buffer b
  return new Promise((resolve, reject) => {
    let data = Buffer.from('');

    array.forEach(item => {
      // Buffer a
      data = Buffer.concat([data, Buffer.from(item)]);
    });

    resolve(data);
  });
};
```
You can write buffer data to files like so:

```
let writeFile = bitFile => {
  return new Promise((resolve, reject) => {
    fs.writeFile('./files/loop.js', bitFile, (err) => {
      if (err) reject(err);
    });
  });
};
```
