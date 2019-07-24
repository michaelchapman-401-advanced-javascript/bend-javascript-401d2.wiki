Svelte:

Svelte is an awesome javascript library much like React and Vue which allow you to create large spa application that run quickly.

The most notable thing about svelte is the syntax. A Svelte component could look like:
```
<script>
	let numbers = [1, 2, 3, 4];

	function addNumber() {
		numbers.push(numbers.length + 1);
	}

	$: sum = numbers.reduce((t, n) => t + n, 0);
</script>

<p>{numbers.join(' + ')} = {sum}</p>

<button on:click={addNumber}>
	Add a number
</button>
```

As you can see, we have no import statements and no boilerplate aside from the main <script> tags where the functionality will always go. As you can see, just like in react the functionality is above the HTML elements that will be displayed on the dom. State is defined as variables and you can add side effects for function calls or state changes by using the $: syntax as seen above. 

Svelte is described as a compiler that takes your declarative components and converts them into efficient JavaScript that surgically updates the DOM. It is a completely new way of writing javascript code. The compiler takes the Svelte code and compiles it into what they describe as perfect javascript which I determined to mean javascript that consistently follows best practices and conventions. 