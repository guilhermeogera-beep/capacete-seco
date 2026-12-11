# Capacete Seco Pro

Secador de capacete com gerador de ozônio, controlado por ESP32-C3 Mini via PWA instalável.

---

## Como funciona

O ESP32 opera em **modo híbrido**:

- **Configurado** (uso normal): conecta no Wi-Fi de casa. O celular fica na mesma rede, **com internet**, e acessa o secador em `http://secador.local`.
- **Não configurado / fora de casa**: se não encontrar a rede salva, abre o próprio Wi-Fi `Secador-XXXX` (modo AP) em `http://4.3.2.1`. O sufixo `XXXX` é único por aparelho (derivado do número de série do chip), gerado automaticamente — o mesmo firmware gera um nome diferente em cada unidade.

### Primeira configuração
1. Instale o PWA no celular.
2. Conecte no Wi-Fi do aparelho (começa com `Secador-`, ex: `Secador-A1B2`).
3. A tela do secador **abre sozinha** (captive portal — o mesmo popup de Wi-Fi de hotel/aeroporto). Se não abrir, use o app → **Conectar ao Secador**. Na tela de controle, toque no botão **Cadastrar Wi-Fi de casa**.
4. Opcionalmente, dê um **nome ao aparelho** (ex: "Capacete Garagem") no campo do topo do formulário. Toque na sua rede na lista de redes encontradas (ou digite o nome, se ela for oculta), informe a senha e salve. O ESP32 conecta na rede **sem reiniciar** — a tela acompanha o progresso e **abre o controle sozinha** ao concluir.

> O nome do aparelho é opcional. Se não for definido, fica o nome automático `Secador-XXXX`. Ele aparece na tela de controle e vira o nome do Wi-Fi de configuração (caso precise reconfigurar). Fica salvo na EEPROM (endereço 200).

### Uso no dia a dia
1. Mantenha o celular no Wi-Fi de casa (com internet).
2. Abra o app → **Conectar ao Secador** (vai para `http://secador.local`).
3. Selecione o ciclo e inicie. O ESP32 controla ventilador e ozônio pelos relês.
4. Um contador regressivo mostra o tempo restante; a página recarrega sozinha ao terminar.

> O PWA tem **um único botão** (Conectar ao Secador), que aponta sempre para `secador.local`. Como o mDNS roda também no modo AP, o mesmo endereço funciona na primeira vez. A gestão do Wi-Fi (cadastrar/esquecer) fica dentro da tela de controle, junto com os ciclos. Há um link discreto de "Acesso direto" (`4.3.2.1`) como reserva caso o `.local` não resolva em algum Android antigo.

---

## ⚠️ Segurança — Ozônio

O ozônio (O₃) é um gás oxidante e **tóxico para respirar** em alta concentração. A tela inicial do PWA exibe um aviso de segurança que **precisa ser confirmado** (checkbox) antes de liberar os botões de acesso ao secador.

- Não use em ambiente fechado e ocupado por pessoas ou animais.
- Use em local ventilado e não respire o gás durante o ciclo.
- Após o ciclo, ventile o ambiente antes de usar o capacete.
- Mantenha longe de crianças, animais e plantas.
- Pessoas com problemas respiratórios devem ter cuidado redobrado.

A confirmação fica salva no navegador (`localStorage`), mas o aviso permanece sempre visível.

---

## Hardware

### Lista de componentes

| Componente | Descrição |
|---|---|
| ESP32-C3 Mini | Microcontrolador principal (Wi-Fi + servidor HTTP), alimentado pelo pino **3V3** |
| Módulo relé 2 canais, 3,3V | Aciona ventilador e gerador de ozônio (lógica invertida: LOW = ON) |
| Ventilador 110/220V | Circula ar dentro do capacete — ligado direto na tomada, pelo relé 1 |
| Gerador de ozônio 110/220V | Purifica o interior do capacete — ligado direto na tomada, pelo relé 2 |
| Fonte 3,3V (entrada 110/220V) | Alimenta o ESP32 e o módulo relé |

### Pinagem e ligações

| Função | Ligação |
|---|---|
| Ventilador (relé 1) | GPIO 4 → IN1 |
| Gerador de ozônio (relé 2) | GPIO 2 → IN2 |
| Alimentação | Fonte + → 3V3 do ESP e VCC do relé; Fonte − → GND dos dois |
| Potência | Fase → COM 1 e COM 2; NO 1 → ventilador; NO 2 → gerador; neutro direto nas cargas. **NC não é usado.** |

> O módulo relé usa **lógica invertida**: `LOW` liga o dispositivo, `HIGH` desliga.
>
> O esquema completo (desenho da fiação, função de cada pino, o que cada relé faz e passos de montagem) está em [`esquema-eletrico.html`](esquema-eletrico.html). Abra no navegador e use Ctrl+P para imprimir.

---

## Estrutura do projeto

```
Documentos/Aplicativos criados/secador de capacete/
├── index.html           # PWA — tela de instalação e conexão
├── manifest.json        # Manifesto do PWA (ícone, nome, display)
├── service-worker.js    # Cache offline da tela de instalação
├── icons/
│   ├── icon-192.png     # Ícone do app (192×192)
│   └── icon-512.png     # Ícone do app (512×512)
├── secador_Capacete/
│   └── secador_Capacete.ino  # Firmware do ESP32-C3 Mini (versão oficial)
├── subir-firmware.bat   # Compila e envia o firmware sem abrir a IDE (duplo clique)
├── subir-firmware.ps1   # Lógica do script acima
├── firmware/            # .bin gerados pelo script (um por versão)
└── versoes antigas/     # Arquivos antigos, só para consulta — não gravar
```

> Sobem para o GitHub Pages apenas os arquivos do PWA (`index.html`, `manifest.json`, `service-worker.js`, `icons/`, e opcionalmente o `README.md`). O `.ino` tem a senha de atualização: **não publique**.

---

## Ciclos de operação

### Ciclo 1 — Ventilador
Ventilador ligado continuamente pelo tempo selecionado (1–12 h).

### Ciclo 2 — Purificar
Ozônio pulsado durante o tempo selecionado:
- **Bloco de 10 min**: ozônio 30 s ligado / 5 s desligado (ventilador substitui nos 5 s)
- **Pausa de 3 min** entre blocos (tudo desligado)
- Repete até atingir o tempo total

### Ciclo 3 — Alternando
Alterna entre ventilação e ozônio enquanto o tempo total não esgota:
- **30 min** de ventilador contínuo
- **10 min** de ozônio pulsado (mesmo padrão 30 s/5 s do Ciclo 2)
- **Pausa de 3 min**
- Repete

### Ciclo 4 — Personalizado
Configura separadamente o tempo de ventilação e de ozônio:
- **Fase 1**: ventilador contínuo por H:MM (0:00–12:59). Se 0:00, pula direto para Fase 2.
- **Fase 2**: ozônio pulsado por H:MM total (0:00–5:59), dividido em blocos de 10 min com pausas de 3 min.

---

## Rede Wi-Fi

### Modo STA (conectado na rede de casa — uso normal)
| Parâmetro | Valor |
|---|---|
| Endereço | `http://secador.local` (mDNS) |
| IP | atribuído pelo roteador (DHCP) |
| Porta | 80 |

### Modo AP (configuração / sem rede de casa)
| Parâmetro | Valor |
|---|---|
| SSID | `Secador-XXXX` (único por aparelho) |
| Senha | `12345678` |
| IP do ESP32 | `4.3.2.1` |
| Porta | 80 |

> **mDNS (`secador.local`)** funciona nativamente no iOS (Safari) e no Android moderno (Chrome). Em alguns Android antigos o `.local` pode não resolver — nesse caso, descubra o IP do secador na página **Configurar Wi-Fi** (que mostra o IP atual) e acesse por ele, ou reserve um IP fixo no roteador.

---

## API HTTP do ESP32

### `GET /`
Retorna a interface de controle completa (HTML embutido no firmware).

No topo aparece o cartão **"Instale o app"**, com um link para o PWA (`URL_APP` no firmware). Ele testa se o celular tem internet. No Wi-Fi do secador não tem, e o popup do captive portal não consegue instalar app, então o cartão explica que a instalação é feita depois, já na rede de casa. Com internet, vira um botão que abre o app para instalar. O PWA abre esta tela com `?app=1`, e aí o cartão some de vez nesse navegador (fica gravado no `localStorage`).

### `GET /wifi`
Página para configurar o Wi-Fi de casa (SSID e senha).

### `POST /savewifi`
Salva as credenciais na EEPROM e conecta na rede de casa **sem reiniciar** (modo AP+STA, o celular não se desconecta). Campos do formulário: `s` (SSID), `p` (senha), `nome` (nome personalizado do aparelho, opcional). Enviado por POST (senha não vai na URL), aceita caracteres especiais e remove espaços acidentais. Retorna uma página que acompanha o progresso e abre o controle automaticamente ao conectar.

Após conectar, o Wi-Fi de configuração (`Secador-XXXX`) é mantido por **5 minutos** e depois desligado automaticamente — o secador fica só na rede de casa, sem precisar reiniciar. Em um novo boot, o AP já não é criado quando a rede de casa é encontrada.

### `GET /scan`
Lista as redes Wi-Fi que o secador enxerga, para escolher na tela de configuração. A busca roda em segundo plano (não trava os ciclos). Responde `{"procurando":true}` enquanto busca, ou `{"redes":[{"s":"nome","r":-60,"l":1}]}` com até 20 redes, sem repetir nomes, da mais forte para a mais fraca (`r` = sinal em dBm, `l` = 1 se tem senha). Com `?novo=1` faz uma busca nova. No modo de configuração, uma busca já é feita ao ligar, para a lista abrir pronta. Só aparecem redes de 2,4 GHz, porque o ESP32-C3 não enxerga 5 GHz.

### `GET /status`
Retorna o estado da conexão Wi-Fi em JSON: `{"st":<código>,"ip":"<ip>"}`. Usado pela página de "Conectando..." para detectar o sucesso e avançar sozinha.

### `GET /update` e `POST /update`
Página protegida por senha (`OTA_USUARIO` / `OTA_SENHA` no firmware) para atualizar o firmware pelo navegador, enviando o arquivo `.bin`. Ver [Atualização sem cabo](#atualização-sem-cabo-ota).

### Captive portal (modo AP)
Enquanto o Wi-Fi `Secador-XXXX` está ativo:
- o DHCP já entrega ao celular o endereço da página (`enableDhcpCaptivePortal`, opção 114 — Android 11+ e iPhone usam isso para abrir o popup na hora);
- um servidor DNS responde qualquer endereço com o IP do secador (`4.3.2.1`), e os testes de internet de cada sistema (`/generate_204`, `/hotspot-detect.html`, `/ncsi.txt`, `/connecttest.txt` etc.) recebem um redirecionamento sem cache para `/`.

O IP é `4.3.2.1`, e não `192.168.4.1`, porque alguns Androids ignoram respostas de DNS que apontam um site da internet para um IP de rede local e aí não abrem o popup. É a mesma receita do firmware do cajado. Assim o teste de internet do celular (iOS `captive.apple.com`, Android `connectivitycheck.gstatic.com`, Windows `msftconnecttest.com`) cai na página do secador e o sistema abre a tela sozinho. Na rede de casa (modo STA) o captive portal fica desligado.

### `GET /forgetwifi`
Restaura o estado de fábrica: apaga a rede salva (flag, SSID e senha) **e o nome personalizado**, e reinicia em modo AP com o nome automático `Secador-XXXX`. Útil antes de enviar o aparelho a outra pessoa ou ao trocar de rede.

### `GET /set`
Configura e inicia um ciclo. Parâmetros:

| Parâmetro | Tipo | Intervalo válido | Descrição |
|---|---|---|---|
| `c` | int | 1–4 | Número do ciclo |
| `t` | int | 1–12 | Duração em horas (ciclos 1–3) |
| `v4h` | int | 0–12 | Ciclo 4: horas de ventilação |
| `v4m` | int | 0–59 | Ciclo 4: minutos de ventilação |
| `o4h` | int | 0–5 | Ciclo 4: horas de ozônio |
| `o4m` | int | 0–59 | Ciclo 4: minutos de ozônio |

Exemplo: `http://4.3.2.1/set?c=1&t=3` inicia o Ciclo 1 por 3 horas.

Após receber os parâmetros, o ESP32 redireciona para `/` com status 303.

---

## Mapa de memória EEPROM

| Endereço | Variável | Intervalo |
|---|---|---|
| 0 | Ciclo atual | 1–4 |
| 1 | Horas configuradas (ciclos 1–3) | 1–12 |
| 2 | Ciclo 4: horas de ventilação | 0–12 |
| 3 | Ciclo 4: minutos de ventilação | 0–59 |
| 4 | Ciclo 4: horas de ozônio | 0–5 |
| 5 | Ciclo 4: minutos de ozônio | 0–59 |
| 100 | Flag de Wi-Fi salvo (`0xA5` = sim) | — |
| 101–132 | SSID do Wi-Fi de casa | texto |
| 133–196 | Senha do Wi-Fi de casa | texto |
| 200–231 | Nome personalizado do aparelho | texto |

Valores fora dos intervalos válidos são corrigidos automaticamente na inicialização. EEPROM suporta ~100.000 ciclos de escrita.

---

## Comportamento na inicialização

O ESP32 inicia rodando automaticamente o último ciclo salvo na EEPROM ao ser ligado na tomada, sem necessidade de abrir a interface.

---

## Compilando e gravando o firmware

### Dependências (Arduino IDE)

- Board: **ESP32-C3** via `esp32` by Espressif (≥ 3.x)
- Bibliotecas inclusas no SDK (não precisa instalar nada): `WiFi`, `WebServer`, `ESPmDNS`, `DNSServer`, `Update`, `ArduinoOTA`, `EEPROM`, `esp_task_wdt`

### Configurações no Arduino IDE

| Campo | Valor |
|---|---|
| Board | ESP32C3 Dev Module |
| USB CDC On Boot | Enabled |
| Flash Size | 4MB |
| Partition Scheme | Default 4MB with spiffs (**precisa ter OTA** — não use "Huge APP / No OTA") |

### Passos

1. Abra `secador_Capacete/secador_Capacete.ino` no Arduino IDE.
2. **Troque a senha `OTA_SENHA`** no topo do arquivo (e aumente `VERSAO_FIRMWARE` a cada versão nova).
3. Selecione a porta COM do ESP32-C3.
4. Clique em **Upload**.

> A primeira gravação com suporte a OTA precisa ser por cabo. Depois disso, as próximas podem ser sem cabo.

### Atualização sem cabo (OTA)

As configurações salvas (Wi-Fi, nome do aparelho, ciclos) **são mantidas** após a atualização. Durante a gravação, ventilador e ozônio ficam desligados; se der erro no meio, o firmware anterior continua funcionando.

**Opção recomendada — Script `subir-firmware.bat`** (não precisa abrir a IDE)

O script compila e envia o arquivo direto para a página `/update` do secador. Como é o PC que conecta no secador, o Firewall do Windows não atrapalha (que é o que faz o envio sem fio da IDE falhar). Requer a Arduino IDE 2 instalada (o script usa o compilador que vem com ela).

| Comando | O que faz |
|---|---|
| `subir-firmware.bat` (duplo clique) | Compila e envia sem cabo para `secador.local` |
| `subir-firmware.bat 192.168.1.42` | Envia sem cabo para esse IP (se `secador.local` não funcionar no PC) |
| `subir-firmware.bat COM5` | Grava por cabo USB — **obrigatório na 1ª vez** |
| `subir-firmware.bat compilar` | Só gera o `.bin` em `firmware/` (para enviar pela página `/update`) |
| `subir-firmware.bat portas` | Lista as portas COM |

A senha e a versão são lidas do próprio `.ino`. No fim o script consulta o secador e confirma que a versão nova está rodando. Se você trocar a `OTA_SENHA`, a primeira atualização usa a senha antiga, que é a gravada no aparelho: `subir-firmware.bat 192.168.1.42 -Senha SenhaAntiga`.

**Opção 1 — Pela IDE do Arduino** (o PC precisa estar na mesma rede do secador; pode ser bloqueada pelo Firewall do Windows)
1. Em **Ferramentas → Porta**, escolha a porta de rede **secador** (aparece em "Portas de rede").
2. Clique em **Carregar** e digite a `OTA_SENHA` quando pedir.
3. Se der "No response from device", libere o Arduino IDE / Python no Firewall do Windows (o ESP conecta de volta no PC para baixar o arquivo).

**Opção 2 — Pelo navegador** (funciona do celular ou PC, inclusive em aparelho de cliente)
1. Na IDE: **Sketch → Exportar binário compilado**. O arquivo fica em `secador_Capacete/build/…/secador_Capacete.ino.bin` — use **esse** (não o `.merged.bin`, `bootloader.bin` nem `partitions.bin`).
2. Abra `http://secador.local/update` (ou `http://4.3.2.1/update` conectado no Wi-Fi `Secador-XXXX`) em um navegador normal — não no popup de login do Wi-Fi.
3. Entre com usuário `admin` e a `OTA_SENHA`, escolha o `.bin` e toque em **Enviar e atualizar**. A barra mostra o progresso; no fim o secador reinicia e a nova versão aparece no rodapé da tela de controle.

> Teste cada firmware novo em um aparelho de bancada antes de atualizar os aparelhos de clientes: um firmware que trave no boot só volta a funcionar com gravação por cabo.

---

## Hospedando o PWA

O PWA (`index.html`, `manifest.json`, `service-worker.js`, `icons/`) precisa ser servido via **HTTPS** para que a instalação funcione em Android/Chrome.

Opções recomendadas:
- **GitHub Pages**: suba os arquivos em um repositório e ative Pages. Configure `start_url` e `scope` no `manifest.json` com o caminho correto (ex: `/capacete-seco/`).
- **Qualquer servidor HTTPS**: copie os arquivos para a raiz ou subpasta.

> O Service Worker só funciona em HTTPS (ou `localhost` para desenvolvimento).

---

## Solução de problemas

### "secador.local" não abre (erro de digitação / site não encontrado)
1. O celular está **na mesma rede Wi-Fi** que o secador? (e não na rede de visitantes, que costuma isolar dispositivos)
2. O firmware desativa o *modem sleep* do Wi-Fi (`WiFi.setSleep(false)`) — sem isso o ESP "dorme" e perde as consultas mDNS, fazendo o `.local` falhar de forma intermitente. Se estiver com firmware antigo, regrave.
3. O hostname `secador` também é registrado no roteador via DHCP — em muitos roteadores, `http://secador/` funciona como alternativa.
4. Alguns Android antigos não resolvem `.local`. Nesse caso, descubra o IP do secador na lista de dispositivos do roteador (ou na tela de configuração) e acesse pelo IP; se possível, reserve um IP fixo.

### O ventilador demora a ligar quando o secador é ligado na tomada
Corrigido: o ventilador agora liga imediatamente no boot, **antes** da conexão Wi-Fi (que pode levar até 20 s). Se ainda demorar, regrave o firmware atualizado.

### O ESP não conecta no Wi-Fi e fica no modo AP
1. **A rede é 2.4GHz?** O ESP32-C3 **não funciona em 5GHz**. Cadastre o nome da rede de 2.4GHz. Se o roteador usa o mesmo nome para as duas bandas, ative/garanta a banda 2.4GHz.
2. **A senha está correta?** Diferencia maiúsculas e minúsculas.
3. **Alcance:** o secador precisa estar dentro do alcance do roteador.
4. **Veja o motivo no app:** ao cair no modo AP após uma tentativa, a página **Configurar Wi-Fi** mostra qual rede falhou e as dicas acima.
5. **Veja o log:** conecte o ESP por USB, abra o **Serial Monitor a 115200 baud** e reinicie. Ele imprime a rede tentada, o IP obtido (se conectar) ou o código de status do Wi-Fi em caso de falha.

**Como ler o código de status do Wi-Fi:**
| Código | Significado | Causa provável |
|---|---|---|
| 3 | Conectado | — (sucesso) |
| 1 | Rede não encontrada | Rede é 5GHz, nome errado ou fora de alcance |
| 6 / 4 | Encontrou mas não conectou | **Senha incorreta** (diferencia maiúsculas, ou espaço invisível no fim) |

> O teclado do celular às vezes adiciona um espaço invisível no início/fim do nome ou da senha (causa comum de status 6). O firmware remove esses espaços automaticamente ao salvar, e os campos têm autocorreção/autocapitalização desativadas.

## Limitações conhecidas

- A senha do **modo AP de configuração** (`12345678`) é fixa no firmware. Vale apenas durante a configuração inicial; no uso normal o secador fica na rede de casa.
- A senha do Wi-Fi de casa é guardada na EEPROM em texto puro. Para reconfigurar de uma rede para outra, basta abrir **Configurar Wi-Fi** novamente.
- **Antes de enviar o aparelho a outra pessoa**, use o botão **Esquecer Wi-Fi salvo** (na página de configuração) para restaurar o estado de fábrica — apaga a rede salva e o nome personalizado, voltando ao `Secador-XXXX`. Assim o aparelho chega zerado e o novo dono configura tudo na primeira vez.
- `millis()` faz rollover após ~49,7 dias, mas a aritmética com `unsigned long` trata isso corretamente.
- O contador regressivo na interface é calculado no lado do cliente (JavaScript) e pode divergir alguns segundos do ESP32 se a página ficar aberta por muito tempo. Um reload manual sincroniza.
