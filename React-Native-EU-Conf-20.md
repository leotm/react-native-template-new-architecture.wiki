# React Native EU 2020 - Virtual Edition (playlist)

https://www.youtube.com/watch?v=QwoQgzBgJu8&list=PLZ3MwD-soTTEGG42-BvoqD0qK0vKV2ygm

Getting the vid names

```js
for (const item of document.getElementsByTagName('h4')) { console.log(item.children[1].innerHTML) }
```

Getting the links

```js
for (const item of document.querySelectorAll('[id=playlist-items]')) { console.log(item.children[0].href) }
// or firstElementChild
```

Putting 'em together

```js
for (const item of document.querySelectorAll('[id=playlist-items]')) { console.log(`[${item.firstElementChild.href}](${item.firstElementChild.firstElementChild.children[2].children[1].children[1].innerHTML})`) }
```