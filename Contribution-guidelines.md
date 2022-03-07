Pull requests are welcome! The best way to develop a cloned react-standalone-form repo before commiting any change is to import and use it on a local react project. It can be done with help of yarn link functionality. All peer dependencies must be linked:

```
cd YOUR_CLONNED_REACT-STANDALONE-FORM_FORK
yarn link
yarn install
cd node_modules/react
yarn link
cd ../react-dom
yarn link

cd YOUR_REACT_PROJECT
yarn link react-standalone-form
yarn link react
yarn link react-dom
```

To apply changes introduced in a source core, run `yarn build`.