# Cómo deshacer un commit en Git

Estas instrucciones sirven para deshacer un commit que **todavía no se ha subido al repositorio remoto**.

## 1. Revisar el historial y el estado

```bash
git log --oneline -3
git status
```

Confirma que el commit que quieres deshacer sea el último (`HEAD`).

## 2. Elegir cómo conservar los cambios

### Deshacer el commit y mantener los cambios preparados

```bash
git reset --soft HEAD~1
```

El commit se elimina, pero sus cambios permanecen en el *staging area*, listos para volver a confirmar con `git commit`.

### Deshacer el commit y mantener los cambios sin preparar

```bash
git reset HEAD~1
```

El commit se elimina y los cambios permanecen en los archivos, pero salen del *staging area*.

### Deshacer el commit y eliminar sus cambios

```bash
git reset --hard HEAD~1
```

> **Advertencia:** esta opción elimina permanentemente del árbol de trabajo los cambios incluidos en el último commit. Revisa antes el resultado de `git status` y asegúrate de tener una copia si los necesitas.

## 3. Volver a comprobar el resultado

```bash
git status
git log --oneline -3
```

## Recuperar un commit eliminado accidentalmente

Si usaste `reset` por error, puedes localizar el commit anterior en el reflog:

```bash
git reflog
git reset --hard <hash-del-commit>
```

## Si el commit ya fue subido

No uses `reset` sobre cambios ya publicados. En ese caso es preferible crear un commit inverso con:

```bash
git revert HEAD
```
