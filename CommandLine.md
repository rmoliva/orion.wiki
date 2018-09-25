Para ejecutar la línea de comandos hay que tener instalado typescript y ts-node globalmente:

```
npm install typescript -g
npm install ts-node -g
```
Asegurarse de que el archivo cli.ts se puede ejcutar:

```
chmod +x cli.ts
```

A partir de aquí se puede ejecutar el programa mediante línea de comandos:

```
$ ./cli.ts -h
Usage: cli.ts [options]

Options:

  -v, --version                output the version number
  -n, --namespace [namespace]  Namespace
  -t, --type [type]            Type
  -c, --count [count]          Number of generated elements
  -h, --help                   output usage information
```
