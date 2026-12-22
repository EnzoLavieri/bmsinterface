# BMS Interface

[English (US)](README.md) | **Português (Brasil)**

Um painel web leve e **somente leitura** para **sistemas de gerenciamento de bateria (BMS) com Bluetooth Low Energy**. Abra no Chrome, pareie com o seu BMS e acompanhe em tempo real o estado de carga, tensão, corrente, potência, temperaturas, tensão de cada célula, balanceamento e proteções ativas. Também funciona no celular.

Não há backend, etapa de build nem dependências. O app inteiro é um único arquivo, o [`bms.html`](bms.html), que conversa direto com a bateria pelo navegador, usando a [Web Bluetooth API](https://developer.mozilla.org/docs/Web/API/Web_Bluetooth_API) (documentação em inglês).

**App online:** <https://enzolavieri.github.io/bmsinterface/bms.html>

## Sumário

- [Funcionalidades](#funcionalidades)
- [Requisitos](#requisitos)
- [Como usar](#como-usar)
- [Modo demonstração](#modo-demonstração)
- [Executando localmente](#executando-localmente)
- [Como funciona](#como-funciona)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como contribuir](#como-contribuir)
- [Solução de problemas](#solução-de-problemas)
- [Aviso legal](#aviso-legal)
- [Licença](#licença)

## Funcionalidades

- **Anel de estado de carga (SOC)**: muda de cor conforme o nível (vermelho abaixo de 20 %, amarelo abaixo de 40 %, verde nos demais casos). Um fluxo animado ao redor do anel indica se a bateria está carregando ou descarregando. Toque em **SOC**, abaixo da porcentagem, para ver uma explicação curta.
- **Indicadores principais**: tensão do pack, capacidade restante / nominal (Ah), corrente (com seta ↑ / ↓ indicando o sentido) e potência em watts. O rótulo da potência muda conforme o estado (potência de carga, consumo instantâneo ou potência em tempo real quando parado).
- **Tempo estimado**: tempo até descarregar (durante a descarga) ou até carregar (durante a carga), calculado a partir da capacidade restante e de uma média suavizada da corrente.
- **Temperaturas e MOSFETs**: todos os sensores NTC informados pelo BMS (T1, T2, …) em °C, mais o estado dos MOSFETs de carga e de descarga (verde quando ON, vermelho quando OFF). MOSFET em OFF significa que o BMS está bloqueando aquele sentido, por exemplo por causa de uma proteção ou de bateria cheia.
- **Células**: uma barra por célula com a respectiva tensão, a maior célula destacada em amarelo e a menor em azul, e o símbolo ⇄ em cada célula que está sendo balanceada. As cores se adaptam à química selecionada.
- **Informações do pack**: maior célula, menor célula e delta (diferença) ficam sempre visíveis. Expanda a seção para ver também a média das células e o número de ciclos. O delta fica verde abaixo de 20 mV, amarelo abaixo de 50 mV e vermelho acima disso.
- **Proteções**: lista cada proteção ativa (sobretensão e subtensão, temperatura alta e baixa, sobrecorrente, curto-circuito, erro no chip AFE, bloqueio por software) ou uma mensagem verde de "Nenhuma proteção ativa".
- **Sessão** (expansível): energia carregada e consumida em watt-hora desde que você conectou, pico de corrente de carga e de descarga, maior delta entre células, maior temperatura e tempo decorrido. O botão **Zerar** reinicia os contadores. A energia é estimada integrando tensão × corrente a partir das leituras, então é uma boa indicação, mas não um valor de medidor.
- **Modelo do BMS**: depois de conectar, o nome e a versão do hardware informados pelo BMS (por exemplo `JBD-SP04S034-L4S-30A-B-U-00`) aparecem abaixo do nome do dispositivo.
- **Integridade dos dados**: todo quadro recebido tem o checksum verificado, e os corrompidos são descartados. Se vários seguidos falharem, o cabeçalho mostra "erro de checksum".
- **Químicas pré-configuradas**: Li-ion (3,0–4,2 V por célula) e LiFePO4 (2,5–3,65 V por célula).
- **Modo demonstração**: simula um pack de 13 células para você testar a interface sem hardware.
- **Layout responsivo**: em telas estreitas as células viram uma lista compacta, e as animações respeitam `prefers-reduced-motion`.
- **Somente leitura por design**: o app envia apenas requisições de leitura. Nunca grava configurações no BMS.

## Requisitos

| O quê | Detalhes |
| --- | --- |
| Navegador | Um navegador baseado em Chromium com Web Bluetooth: Chrome ou Edge no Android, Windows, macOS, Linux ou ChromeOS. Firefox e Safari não suportam Web Bluetooth, e o Chrome no iOS também não, pois usa o motor de navegação da Apple. |
| Origem da página | HTTPS ou `localhost`. O link do GitHub Pages acima atende a esse requisito. |
| Bluetooth | Um adaptador Bluetooth Low Energy ligado. No Android, pode ser necessário permitir dispositivos próximos ou localização para o navegador. |
| BMS | Um BMS BLE que exponha o serviço GATT `0xFF00` e use o protocolo no estilo JBD / Xiaoxiang "Smart BMS" (veja [Como funciona](#como-funciona)). |

> A maioria dos BMS BLE aceita apenas uma conexão por vez. Feche o aplicativo do fabricante antes de conectar.

## Como usar

1. Abra o [app online](https://enzolavieri.github.io/bmsinterface/bms.html) no Chrome ou no Edge, ou [execute localmente](#executando-localmente).
2. Ligue o BMS e confirme que o Bluetooth está ativado e que nenhum outro app está conectado a ele.
3. Toque em **Conectar**. O navegador mostra um seletor de dispositivos com os BMS que anunciam o serviço `0xFF00`. Escolha o seu e confirme.
4. O indicador de status fica verde, o cabeçalho mostra o nome do dispositivo (e, instantes depois, o modelo do BMS) e o painel é atualizado a cada 2 segundos. Toque em **Desconectar** quando terminar.
5. No final da página, a setinha (▾) revela controles extras:
   - o seletor de **química da bateria** (*Química da bateria*): `Li-ion` ou `LiFePO4`. Escolha a que corresponde ao seu pack, pois ela define a escala das barras das células e as cores de alerta de tensão baixa/alta.
   - o botão **Demo** (veja abaixo).

### Lendo o painel

| Rótulo na interface | Significado |
| --- | --- |
| Tensão | Tensão total do pack |
| Capacidade | Capacidade restante / nominal em Ah |
| Corrente | Corrente em A. ↑ indica carga e ↓ indica descarga |
| Potência de carga / Consumo instantâneo / Potência em tempo real | Potência durante a carga / consumo atual / potência quando parado |
| Tempo até descarregar / Tempo até carregar / Tempo estimado | Tempo até esvaziar / tempo até encher / exibido quando parado ou sem como calcular (`--`) |
| Temperaturas e MOSFETs | Sensores de temperatura e o estado dos MOSFETs de carga (*Carga*) e de descarga (*Descarga*), ON ou OFF |
| Informacoes → Máx / Mín / Delta / Média / Ciclos | Maior célula / menor célula / diferença entre elas / média das células / ciclos de carga |
| Células | Tensão de cada célula (C1, C2, …). O ⇄ acende enquanto a célula está sendo balanceada |
| Proteções | Proteções ativas, ou "Nenhuma proteção ativa" |
| Sessão → Carregado / Consumido | Energia que entrou na bateria / saiu dela desde o início da sessão |
| Sessão → Pico de carga / Pico de descarga / Delta máx / Temp. máx / Duração | Maior corrente de carga / maior corrente de descarga / maior delta entre células / maior temperatura / tempo decorrido |

## Modo demonstração

Sem uma bateria por perto? Abra a setinha no final da página e toque em **Demo**. O painel é preenchido com dados simulados (13 células, SOC de 72 %, dois sensores de temperatura e a célula 7 em balanceamento). Dois botões aparecem no topo do painel, **↑ Carga** e **↓ Descarga**, para visualizar os dois sentidos da corrente. Toque em **Parar demo** para sair do modo demonstração. O tempo estimado e os contadores da sessão também funcionam no modo demonstração. Iniciar uma conexão real também encerra a demonstração.

## Executando localmente

Não é preciso instalar nada. Clone o repositório e abra o `bms.html` direto no navegador (suficiente para o modo demonstração) ou sirva-o por `localhost` para garantir que o Web Bluetooth funcione:

```sh
git clone https://github.com/EnzoLavieri/bmsinterface.git
cd bmsinterface
python -m http.server 8000
```

Depois acesse <http://localhost:8000/bms.html>. Qualquer outro servidor de arquivos estáticos também serve.

## Como funciona

O app usa a Web Bluetooth API para se conectar ao serviço GATT `0xFF00` e troca quadros (frames) com o BMS por duas características:

| Característica | Sentido | Função |
| --- | --- | --- |
| `0xFF01` | BMS → navegador (notificações) | Respostas |
| `0xFF02` | navegador → BMS (escrita) | Requisições de leitura |

**Quadro de requisição** (para o registrador `reg`): `DD A5 <reg> 00 <chk_hi> <chk_lo> 77`, onde o checksum é `0x10000 − reg`.

**Quadro de resposta**: `DD <reg> <status> <len> <dados…> <chk_hi> <chk_lo> 77`, onde o status `00` indica sucesso (`80` é erro) e o checksum é `0x10000 − (status + len + soma dos bytes de dados)`. As respostas podem chegar divididas em várias notificações, então os bytes recebidos são armazenados em um buffer e remontados antes de serem interpretados. Um quadro cujo marcador final ou checksum não confere é descartado, e o parser volta a se sincronizar no próximo `DD`.

A cada 2 segundos o app solicita dois registradores, com 350 ms de intervalo entre eles. Logo depois de conectar, ele pede também um terceiro, uma única vez:

| Registrador | Conteúdo |
| --- | --- |
| `0x03` | Informações básicas: tensão total (10 mV), corrente (com sinal, 10 mA), capacidade restante e nominal (10 mAh), número de ciclos, máscara de balanceamento das células, proteções, SOC (%), estado dos MOSFETs, número de células e temperaturas dos NTCs (unidades de 0,1 K) |
| `0x04` | Tensão das células (mV) |
| `0x05` | Nome e versão do hardware, em texto ASCII (pedido uma vez por conexão) |

No byte de estado dos MOSFETs, o bit 0 é o MOSFET de carga e o bit 1 é o de descarga (`1` significa ON). As flags de proteção, do bit 0 ao bit 12, são: sobretensão de célula, subtensão de célula, sobretensão do pack, subtensão do pack, temperatura alta na carga, temperatura baixa na carga, temperatura alta na descarga, temperatura baixa na descarga, sobrecorrente na carga, sobrecorrente na descarga, curto-circuito, erro no chip AFE e bloqueio por software.

O BMS só é consultado para *ler* esses três registradores.

## Estrutura do projeto

```
bmsinterface/
├── bms.html                    # O app inteiro: HTML + CSS + JavaScript
├── README.md                   # Inglês (EUA)
├── README.pt-BR.md             # Este arquivo (português do Brasil)
└── .github/workflows/
    └── static.yml              # Publica o repositório no GitHub Pages a cada push na main
```

Dentro do `bms.html`, o `<script>` está organizado em seções comentadas: **Recepção e parser** (buffer de recepção, validação do checksum e interpretação dos quadros), **Sessão** (energia, picos e média da corrente), **Interface** (renderização), **Bluetooth** (conexão e polling) e **Modo demo** (dados simulados). Os limites de cada química ficam na constante `CHEMISTRIES` e os nomes das proteções em `PROTECTION_NAMES`.

### Publicação

Todo push na `main` dispara o [workflow do GitHub Actions](.github/workflows/static.yml), que publica a raiz do repositório no GitHub Pages. O app fica disponível em `/bms.html`. Não há nada para compilar.

## Como contribuir

Contribuições são muito bem-vindas, seja um relato de bug, uma correção, uma funcionalidade nova ou o resultado de um teste com o seu BMS.

### Primeiros passos

1. Faça um **fork** do repositório e clone o seu fork.
2. Crie uma branch a partir da `main`:
   ```sh
   git checkout -b feat/descricao-curta
   ```
3. Edite o `bms.html` e teste ([execute localmente](#executando-localmente)). Use o [modo demonstração](#modo-demonstração) para trabalhar na interface e um BMS real sempre que mexer no código de Bluetooth ou no parser.
4. Faça os commits seguindo o [Conventional Commits](https://www.conventionalcommits.org/pt-br/), padrão que o histórico recente já usa: `feat:`, `fix:`, `style:`, `docs:`, `refactor:`.
5. Envie a branch e abra um **pull request** para a `main`. Descreva o que mudou e por quê. Em mudanças visuais, inclua capturas de tela de antes e depois e, se for relevante, informe qual BMS e navegador você usou nos testes.

### Diretrizes

- **Mantenha simples**: um único arquivo, sem ferramentas de build e sem dependências externas. Discuta em uma issue antes de adicionar qualquer uma delas.
- **Mantenha somente leitura**: o app garante que nenhum parâmetro é gravado no BMS, pois uma escrita errada pode alterar limites de proteção de baterias reais. Mudanças que enviem qualquer coisa além de requisições de leitura precisam ser discutidas antes em uma issue.
- **Teste os dois layouts**: desktop e tela estreita de celular (use a barra de dispositivos do navegador). Celulares na horizontal têm regras próprias no CSS.
- **Preserve a acessibilidade**: mantenha funcionando os atributos ARIA, o suporte ao teclado (por exemplo, <kbd>Esc</kbd> fecha o balão do SOC) e o tratamento de `prefers-reduced-motion`.
- **Não quebre o modo demonstração**: é com ele que a maioria dos colaboradores valida mudanças de interface sem precisar de uma bateria.
- **Um assunto por pull request**, com commits pequenos e focados.

### Relatando bugs

Abra uma [issue](https://github.com/EnzoLavieri/bmsinterface/issues) informando:

- navegador e versão, e sistema operacional;
- marca e modelo do seu BMS (e o firmware, se souber);
- o que você esperava e o que aconteceu;
- mensagens do console do navegador (<kbd>F12</kbd> → Console) e uma captura de tela, se o problema for visual.

### Ideias para contribuir

São sugestões, não um roadmap fechado:

- **Traduções**: os textos da interface estão fixos em português. Extraí-los e adicionar uma versão em inglês com troca de idioma seria uma ótima primeira contribuição.
- **Lista de hardware testado**: conte quais modelos de BMS e dispositivos funcionam para você, para documentarmos aqui.
- **Outros protocolos** (por exemplo, outras famílias de BMS BLE) e **reconexão automática** quando a conexão cair.
- **Histórico**: um pequeno gráfico de tensão, corrente ou delta das células ao longo do tempo.
- **Suporte a PWA**, para instalar o painel e abri-lo offline.

## Solução de problemas

| Problema | O que tentar |
| --- | --- |
| Alerta dizendo que o navegador não tem Web Bluetooth ("Abra no Chrome…") | Use Chrome ou Edge. Firefox, Safari e o Chrome no iOS não são suportados. |
| O seletor de dispositivos aparece vazio | Verifique se o BMS está ligado e ao alcance, se o Bluetooth está ativado e se o app oficial está fechado. O seletor só lista dispositivos que anunciam o serviço `0xFF00`. No Android, confira também a permissão de dispositivos próximos ou de localização. |
| O status mostra "Erro: …" depois de escolher o dispositivo | O dispositivo pode não expor o serviço ou as características esperadas (`0xFF00`, `0xFF01`, `0xFF02`), ou pode ter derrubado a conexão. Desconecte, reinicie o BMS se necessário e tente de novo. |
| Conectou, mas os valores continuam em `--` | O BMS pode usar outro protocolo ou responder com um status de erro. Abra o console e compartilhe o que aparecer em uma issue. |
| O cabeçalho mostra "erro de checksum" | Vários quadros seguidos chegaram corrompidos, o que pode indicar um sinal Bluetooth fraco ou um BMS que calcula o checksum de outra forma. Aproxime-se do BMS e reconecte. Se persistir, abra uma issue informando o modelo do seu BMS. |
| As cores das células parecem erradas | Selecione a química correta (Li-ion ou LiFePO4) nos controles extras no final da página. |

## Aviso legal

Este é um projeto comunitário e independente. Não é afiliado nem endossado por nenhum fabricante de BMS ou de baterias. O painel serve apenas para monitoramento. Ele não é um dispositivo de segurança e jamais deve substituir as proteções do seu BMS nem boas práticas de gerenciamento de baterias. Use por sua conta e risco.

## Licença

Este repositório ainda não possui um arquivo de licença. Enquanto nenhuma for adicionada, valem as regras padrão de direitos autorais, então abra uma issue e consulte o mantenedor antes de reutilizar o código.
