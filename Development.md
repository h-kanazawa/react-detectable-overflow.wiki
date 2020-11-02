# Develop with demo app

- Build this project. The built product is output to `dist/` directory.

```
$ yarn build
```

- yarn link at top of this repository.

```
$ yarn link
```

- Move to `demo/` and set the link.

```
$ cd ./demo
$ yarn link react-detectable-overflow
```

- yarn start, then access `localhost:3000` with your browser.
  - If port 3000 has been already used, another port is used. 

```
$ yarn start
```

# Set versions

Use `yarn version` command when you version up.

```
$ yarn version
info Current version: 1.2.3
question New version: 1.3.0
```

# Update demo

```
$ ./bin/build-demo.sh
```
