# ssl stuff
MIT issued ssl cert needs to be concatenated manually:

```cat server_domain_cert.cer server_domain_interm.cer >> bundle.crt```
```vim bundle.crt```

and make sure the ---END CERTIFICATE--- and ---BEGIN CERTIFICATE--- has
a new line between it.