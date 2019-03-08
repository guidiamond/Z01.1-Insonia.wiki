### Clonando repositório

```bash
$ git clone URL_DO_SEU_REP
```

Após clonar o repositório devemos baixar os submodules:

```bash
$ git submodule update --init --recursive
```

### Atualizando submodules

As vezes será necessário atualizar o submodule, para isso:

``` bash
$ git submodule foreach 'git stash; git checkout master; git pull'
```

### Configurando upstream (Z01.1 professor)

Referenciando repositório original da disciplina:

```bash
$ git remote add upstream https://github.com/insper/Z01.1
```

### Atualizando repositório do grupo

Atualizando repositório do grupo com alterações feitas no repositório da disciplina:

```bash
$ git fetch upstream
$ git checkout master
$ git merge upstream/master
$ git push origin master
```
