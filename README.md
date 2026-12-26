# scoop-bucket

Instala o [ttv-tui](https://github.com/pedrosatin/ttv-tui), um cliente da Twitch para o terminal, pelo Scoop no Windows:

```powershell
scoop bucket add extras
scoop bucket add pedrosatin https://github.com/pedrosatin/scoop-bucket.git
scoop install pedrosatin/ttv-tui
```

O bucket `extras` fornece o `mpv` e o `streamlink`, que o ttv-tui usa para tocar as lives. Para atualizar, rode `scoop update ttv-tui`.

Dúvidas e problemas: [issues do ttv-tui](https://github.com/pedrosatin/ttv-tui/issues). O manifesto é gerado a cada versão, então não o edite à mão.
