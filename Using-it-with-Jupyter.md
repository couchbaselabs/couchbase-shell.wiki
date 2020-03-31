Like nushell, the couchbase shell has experimental support for jupyter integration.

Note that you need to have `cbsh` on your `$PATH`.

```
> cd couchbase-shell/jupyter
> jupyter kernelspec install ../jupyter --user
> jupyter lab
```

You can now create a new notebook that uses the shell and run each command like you would inside the shell (i.e `clusters`, `kv-get keyname` etc).