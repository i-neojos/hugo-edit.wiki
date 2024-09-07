Welcome to the hugo-edit wiki!

我还是比较喜欢这种模式的风格
```js
function updateContent() {
  invoke('dump_content')
    .then(result => {
      content.value = result;
    })
    .catch(err => {
      console.error(err);
    });
}
```