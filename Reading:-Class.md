React Native:

React Native is a version of React used for creating mobile applications. The structure is very similar to React and still uses jsx, but the elements are different and a lot of the events are different. 

For example, instead of using <p> tags for text and <div> for containers, you use <Text> for text, and <View> got containers. 

Another major change are the events as mentioned above. You no longer have onClick, since there is nothing to click. Instead you would use onPress for press events, but there are also other events like swipping, hard pressing, shaking, etc which aren't available for regular web applications. 

Another major change are how styles are used. Rather than using styles that come from a css file, you control your styles directly from the components. For example:

```
// create styles like this
const styles = StyleSheet.create({
  container: {
    flex: 1,
    marginTop: 50,
    backgroundColor: '#fff',
  },
})

// Use styles like this which will style this View and child elements. 
<View style={styles.container}>
```