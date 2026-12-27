# Video Editor Helper

Aplicação portátil para Windows x64 para rever gravações multicâmara, sincronizar vídeos pelo áudio e copiar excertos de eventos.

**[Descarregar o Video Editor Helper para Windows](https://github.com/joaoribeiro5039/Video-Editor-Helper-Releases/releases/latest)**

**Prazos de licença** — Para abrir licenças de uma semana, de um mês ou com data de fim personalizada, use a versão 1.5.2 ou posterior. As licenças anteriores continuam válidas até ao respetivo prazo. Se ainda estiver a usar a versão 1.5.0, atualize antes de abrir o próximo projeto, uma vez que o endereço do serviço de ativação mudou.

## Primeira utilização

1. Na página da versão, descarregue o ficheiro ZIP com o nome **VideoEditorHelper** e o sufixo **Windows-x64.zip**.
2. Extraia a pasta completa para uma localização com permissão de escrita. Mantenha a pasta `_internal` junto a `VideoEditorHelper.exe`.
3. Abra o executável. Em **License Key Path**, escolha o ficheiro **.lic** recebido em separado. A primeira abertura de um projeto requer Internet e associa a licença ao computador utilizado.
4. Escolha um projeto ou crie um novo. Indique a pasta dos originais e use uma subpasta por câmara.

O editor envia por HTTPS o ficheiro de licença e um identificador derivado do Windows ao [serviço de ativação](https://videoeditorhelper.duckdns.org/). Os vídeos, o áudio e os projetos ficam no computador. Durante a utilização, o editor tenta renovar a autorização a cada 15 minutos. Sem ligação, pode trabalhar até 24 horas desde a última autorização e até ao fim da licença. Para mudar de computador, contacte o administrador.

## Funcionalidades

- Até oito câmaras em simultâneo e reprodução direta dos originais.
- Sincronização por áudio e ajustes manuais na timeline.
- Seleção de um intervalo para copiar apenas um excerto em MP4.
- Modo Help disponível no botão **?**.

## Atualização e verificação

Guarde uma cópia da pasta `Projetos` antes de atualizar e coloque-a junto ao novo executável. Os ficheiros originais devem permanecer acessíveis.

A assinatura do executável usa um certificado autoassinado, pelo que o Windows poderá mostrar um aviso de confiança. Cada versão inclui o certificado público e a soma SHA-256 do ZIP. Os arquivos automáticos “Source code” contêm apenas esta documentação.
