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
$ Usage: cli.ts [options]

Options:

  -v, --version                output the version number
  -l, --locale [locale]        Locale (defaults to 'es')
  -n, --namespace [namespace]  Namespace
  -t, --type [type]            Type
  -c, --count [count]          Number of generated elements (defaults to 1)
  -d, --debug [debug]          Debug (defaults to false)
  -s, --connector [connector]  0-Remote, 1-Local (defaults to 0)
  -h, --help                   output usage information
```
