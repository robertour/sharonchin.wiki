# Less


1. Install less:

```
npm install less -g
```

2. Install clean-css:


```
npm install -g less-plugin-clean-css
```

3. Back up `css/sharon-bootstrap.min.css`


4. Locate and go the folder with the `bootstrap.less` (`less/bootstrap.less`)


5. Compile and compress less:


```
lessc bootstrap.less --clean-css="--s1 --advanced --compatibility=ie8" ../css/sharon-bootstrap.min.css
```