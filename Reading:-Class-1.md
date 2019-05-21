In this reading we learn a bit about test driven development. Test driven development is very important. To mention a few reasons from the reading it causes you to think about the algorithm you are trying to write through a different perspective than you would normally have just by jumping to code, it makes debugging much easier due to the test telling you where your algorithm failed, and it can make coding more fun just from simply writing the tests. 

Taking a test driven approach to coding can also do things for you code itself. You will end up with a much more clean and refined algorithm, as well as making sure that your functions only do one thing instead of multiple things. It also forces you to test as you move through your code which causes you to pause between functions only testing one at a time. This can make finishing a project much faster since you are spending less time on bugs and more time writing quality functions. 

Tests with jest look like: 

```describe('arithmetic module\'s add function', () => {
     it('Should not take strings', () => {
       let add = arithmetic.add([faker.random.word(), faker.random.word()]);
       expect(add).toBeNull();
     });
   });```