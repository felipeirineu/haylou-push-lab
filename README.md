# Haylou Push Lab

Página que envia um pacote de mostrador (.zip) para o relógio Haylou Solar Ultra (LS23) pelo protocolo de transferência da SiFli, via Web Bluetooth, sem o app oficial.

- Abra `index.html` no Chrome (Android ou Windows) por https ou localhost.
- Conecte ao relógio, escolha o .zip e envie.
- O pacote segue a estrutura `dyn/dynamic_app/qjs_wf/...` e `qjs_aod/...`, com CRC32/MPEG-2 no fim de cada arquivo.

Projeto experimental de uso pessoal. Não é afiliado à Haylou nem à SiFli.


## Estúdio de mostradores

`estudio.html` monta o mostrador **Arco Aberto** no próprio navegador: escolha fonte, cores, tamanhos e o visual do Always On, veja a prévia ao vivo, baixe o pacote .zip ou envie direto para o relógio por Bluetooth.
