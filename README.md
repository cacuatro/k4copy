# K4 Signals — atualizações oficiais

Canal público de distribuição do K4 Signals para Windows, autorizado pelo proprietário.

A versão estável **1.7.53** é cumulativa a partir da **1.3.4**.

## Recuperar a inicialização no Windows

Se o painel não abrir e o Python exibir “No pyvenv.cfg file”, [baixe o reparador da versão 1.7.53](https://github.com/cacuatro/k4copy/raw/refs/heads/main/updates/repair/K4_Signals_Reparo_1.7.53.zip). Extraia o ZIP inteiro e execute `REPARAR_E_ATUALIZAR.bat` com o mesmo usuário do Windows. O reparador verifica o pacote assinado, tenta recuperar o ambiente Python e abre apenas o painel. Confira a conta e o modo antes de clicar em **Iniciar acompanhamento**.

Nas instalações que abrem normalmente, a atualização automática continua disponível. A versão 1.7.53 adapta os atalhos padrão reconhecidos para verificar a falta do arquivo de configuração antes de abrir o painel. Se necessário, o reparador manual pode criar um ambiente separado, preservando o anterior. Os eventos de recuperação ficam em `data/startup.log`. As regras de negociação permanecem as da 1.7.52.

O SHA-256 do ZIP de reparo é `ea7242dc7228081732cb3ff8c1a4c91b42f856ceffa30fc4e4455cf2ed521ed1`.

## Atualizações automáticas

O cliente consulta `updates/stable.json` após 15 segundos e a cada cinco minutos, enquanto o painel está aberto. A preferência pode ser desligada no rodapé. Instale o FIX 1.6.0 uma vez para habilitar o atualizador.

Cada pacote é assinado com RSA-3072/SHA-256 e possui verificação de tamanho e hashes. O aplicativo contém somente a chave pública. Não precisa de token GitHub na VPS. Os arquivos `.zip.b64` são ZIPs codificados em base64; não devem ser extraídos sem decodificar. A codificação permite a distribuição por arquivos de texto no GitHub.

O atualizador aguarda tarefas e configuração alterada sem salvar; solicita parada cooperativa, aguarda encerramento, guarda backup, aplica arquivos permitidos e verifica componentes. Reabre o painel e tenta retomar acompanhamento somente se já estava ativo. Existe pausa operacional durante atualização e reconexão. Falha de validação provoca rollback de código e bloqueio da mesma versão.

Não contém contas, credenciais, sessão Telegram, banco, logs ou chave privada de assinatura. Dados operacionais não são enviados a este repositório.

Os testes da versão inicial foram locais: 346 casos passaram. Aplicação nativa no Windows, reconexão com Telegram e execução na corretora precisam de validação no ambiente instalado. Nenhum resultado financeiro ou ausência de interrupção é garantido.

Para publicar versões futuras, use o kit privado de assinatura mantido separadamente. Nunca envie o kit/chave privada para este repositório. Publique pacotes com um novo número de versão e atualize o canal assinado por último, de preferência no mesmo commit. Pacotes existentes não devem ser substituídos. Consulte também as instruções e os relatórios dentro de cada FIX.

##1.7.0

Dan Golden: política local NOW com3 ordens XAUUSD e stop provisório10.00 unidades do preço, completadas por atualização de SL/TP sem duplicar entradas. Checkbox exclusivo Dan, risco e spread preservados. Edição com texto idêntico pode executar primeira entrada fresca sem claim prévio; histórico, mensagens expiradas e reenvios incertos continuam bloqueados. Diagnóstico de cotação inclui causa detalhada. Consulte README dentro do pacote para limites de5min e comportamento em falha parcial.

##1.7.1

Correção conservadora de feed com horário futuro: verifica avanço dos ticks antes de normalizar a diferença, preservando bloqueio de cotação congelada e o padrão UTC. Ajuste isolado por conta/terminal/ativo e registrado no diagnóstico. Não muda o relógio da VPS nem presume o fuso de arquivos históricos. Novas interpretações solicitadas em português brasileiro e apresentação de motivos conhecidos traduzida. Registros técnicos originais preservados. Consulte limites e relatórios no pacote.

## 1.7.2

Leitura conjunta das mensagens recentes e respostas, distinguindo listas de níveis de faixas. Níveis separados podem gerar pendentes SINGLE/MULTIPLE com SL/TP válidos, sem depender da política de faixa BLOCK. Complemento por resposta direta exige origem incompleta ao vivo em até cinco minutos. Pendentes existentes impedem duplicação no mesmo nível; a IA não fornece stop ausente nem reaproveita operação antiga. O stop de 10.00 do Dan continua exclusivo do NOW direto. Motivos em português. Validação local: 362 testes e sobreposição cumulativa desde 1.3.4; sem chamada real ao modelo ou envio à corretora nesta validação.

## 1.7.3

Dan: níveis individuais de pendentes sem SL passam a ter proteção provisória de 15.00 unidades do preço por entrada (BUY 4035 → SL 4020). Sem alvo, uma pendente por nível aguarda os parâmetros posteriores. SL/TP vinculados atualizam a mesma ordem ou posição, sem nova exposição; ampliar risco continua bloqueado. A proteção permanece após reinício. Checkbox exclusivo Dan e diagnóstico da política. Histórico, faixas, condições, falha da IA e ambiguidade não ativam o padrão. Risco e margem do conjunto são verificados antes da primeira ordem. Validação local: 383 testes com IA simulada e FakeMT5, sem envio real à corretora.

## 1.7.4

Amplia a política Dan de SL provisório 15.00 para instruções informais com preço, como Buying slowly, primeira entrada e listas we buying again, sempre com interpretação válida, LIMIT do lado correto e risco verificado. Repetir nível de operação ativa não cria exposição adicional. A recuperação distingue resultados respondidos a outra ideia informal. Regiões históricas incompletas aparecem com motivo de não execução; carregar histórico permanece somente contexto, e a recuperação de ordens antigas continua exigindo sinal completo e prova de preços intactos. Validação local: 393 testes, respostas da IA simuladas e FakeMT5; sem envio real à corretora.

## 1.7.5

Nova aba Andamento do robô reúne os dois grupos com pendentes confirmadas no MT5, nível aguardado, distância com cotação recente, SL/TP, parâmetros aguardados e bloqueios em português. Mostra processo parado, sincronização e dados desatualizados. Região histórica sem liberação não aparece como ordem registrada; envio incerto permanece visível até conciliação. Painel apenas lê registros locais e não chama IA, Telegram ou corretora. A rotina periódica passa a registrar também as cotações verificadas para exibição. Não altera regras de entrada, lote, SL ou risco. Validação local: 416 testes e atualização cumulativa desde 1.3.4; interface Windows ainda depende de conferência no ambiente instalado.

## 1.7.6

Corrige o SL provisório de 15.00 quando a IA seleciona apenas alguns níveis literais de uma lista, como no diagnóstico Dan #16251. Apenas os níveis selecionados geram ordens; os omitidos ficam registrados e não comprovam exposição local. A checagem de cotação considera os níveis selecionados, preservando validações numéricas, risco agregado e não repetição. Corrige também o lote em edição idêntica ainda não enviada, sem permitir repetir envio incerto. Instruções da IA distinguem região citada no Telegram de operação confirmada no MT5. Validação local: 425 testes com respostas simuladas e FakeMT5, sem envio real à corretora. A atualização não reexecuta mensagens antigas.

## 1.7.7

A política Dan considera a lista atual explícita por inteiro, mesmo se a IA selecionar apenas alguns preços por já haver menções no histórico. Só exclui nível com pendente ou posição local confirmada no MT5 do mesmo perfil/grupo/ativo/direção, evitando duplicação. Sem exposição local, a lista 4025/4015/4005/3995/3985 planeja cinco pendentes, com SL 15 por entrada. Todas precisam respeitar cotação, risco agregado e margem; a lista não é reduzida silenciosamente para caber no limite. Diagnóstico distingue seleção da IA, lista original, exposição confirmada e novas pendentes planejadas. Validação local: 429 testes com respostas simuladas e FakeMT5, sem envio real à corretora. Não reexecuta mensagens antigas.

## 1.7.8

O painel distingue sinal não executado de pendente confirmada no MT5. Análises recusadas deixam de aparecer como aguardando resolução de pendência: mostram motivo, horário em Brasília e versão do interpretador, sem sugerir uma fila de aprovação. SL ou TP ainda aguardados do grupo não impedem a ativação de uma pendente já protegida. Mídia sem texto recebe explicação em português. Envios parciais e incertos continuam destacados para conciliação. Mantém a política 1.7.7 de lista completa, SL 15, risco agregado e não repetição; não reexecuta análises antigas. Validação local: 434 testes, atualização cumulativa desde 1.3.4 e assinatura validada pelo cliente 1.7.7; IA simulada e FakeMT5, sem envio real à corretora ou renderização nativa do Windows.
