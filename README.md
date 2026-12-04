# BI Jurídico Densul

Acompanhamento dos processos que o jurídico toca para a Densul: **Cobrança** (clientes vencidos enviados pelo
financeiro) e **Processos Diversos** (trabalhista, monitória, danos morais etc.), com custas, anexos, calendário
de vencimentos e avisos para quem precisa pagar.

## Estrutura

```
app.py          servidor Flask: login, permissões e API
db.py           tabelas do banco (Postgres no Railway, SQLite no computador)
importar.py     importação da planilha Jurídico (.xlsx)
backup.py       backups automáticos (diário, antes de atualizar, antes de importar)
restaurar.py    volta os dados a partir de um backup
templates/      páginas (sistema, login, troca de senha)
static/css      app.css (estrutura) e tema.css (identidade visual)
static/js       app.js (telas)
```

## Perfis

| Ação | Administrador | Jurídico | Financeiro |
|---|---|---|---|
| Ver processos | Todos (ou só as lojas marcadas) | Todos (ou só as lojas marcadas) | Só as lojas marcadas (ou todas) |
| Cadastrar e editar processo, status, andamento, acordo | Sim | Sim | Não |
| Lançar e editar custas | Sim | Sim | Não |
| Marcar custa paga, valor pago, conferir recebimento | Sim | Não | Sim |
| Anexar notas, boletos, comprovantes | Sim | Sim | Sim |
| Usuários, lojas, histórico, backups, importar | Sim | Não | Não |

Tudo o que é feito fica no **histórico**: quem (nome e usuário), quando, o quê, de quanto para quanto e o IP.
Inclui entradas no sistema, tentativas de senha errada, backups e downloads de backup. Ninguém consegue apagar o histórico pelo sistema.
Em Administração > Histórico dá para filtrar por pessoa e buscar por ação, cliente ou nº do processo; dentro de cada processo aparece
o histórico só dele. Para isso funcionar, **cada pessoa precisa ter o próprio usuário** (nada de login compartilhado).

## Login

- O usuário `admin` é criado sozinho na primeira subida. Entra com a `SENHA_PADRAO` e o sistema obriga a criar uma senha própria.
- Novos usuários: Administração > Usuários > Novo usuário. Cada um entra a primeira vez com a `SENHA_PADRAO`.
- Ao criar um usuário, o administrador pode definir uma **senha do primeiro acesso** só para aquela pessoa (em vez da senha padrão). No primeiro login o sistema obriga a criar uma senha própria.
- Para criar um usuário sem entrar no sistema: no Railway, `CRIAR_USUARIO=usuario|Nome|perfil|sim` e `SENHA_INICIAL=<provisória>`. Roda uma vez; depois apague as duas variáveis.
- Esqueceu a senha: o administrador abre o usuário e clica em "Voltar senha para a padrão".
- Se o próprio administrador esquecer: no Railway, crie a variável `RESETAR_SENHA=admin`. Ao reiniciar, a senha volta para a padrão (uma única vez). Para outro reset no futuro, mude o valor (ex.: `admin#2`).

## Autorização de cobranças novas

- No cadastro do usuário, a marcação **"Autoriza cobranças novas lançadas pelo jurídico"** define quem autoriza (ex.: Juliana).
- Cobrança nova lançada por quem não tem essa marcação entra como **Aguardando autorização**: aparece na lista com o aviso,
  mas não soma nos totais, gráficos, link de apresentação nem na planilha espelho.
- Quem autoriza vê o aviso no sino e no Início, e dentro do processo clica em **Autorizar** ou **Recusar** (com motivo).
  O jurídico pode corrigir e **reenviar** uma recusada. Tudo fica no histórico.

## Link de apresentação (sem login)

- Administração > Usuários > **Link de apresentação**: gera um link secreto para quem só vai ver o BI.
- Quem abre não edita nada, não vê CPF/CNPJ nem anexos, não vê cobranças aguardando autorização e não vê Processos Diversos (só a Cobrança aparece). Vê e baixa os boletos das custas (link ou arquivo), mas não os outros anexos.
- No topo aparece o botão **Entrar**: quem tem usuário entra e continua logado por 30 dias naquele navegador. Abrindo o link de novo já logado, a pessoa continua com o próprio acesso (não cai para o modo visualização). É esse link que vai na intranet.
- "Gerar link novo" faz o link anterior parar de funcionar na hora; "Desativar link" desliga. Cada abertura fica no histórico.

## Audiências

- Dentro do processo: **Nova audiência** (data, hora, tipo, local ou link, observação). Só o jurídico e o administrador marcam.
- Aparecem na **Agenda** (lista e calendário, em roxo), no card "Próximos dias" do Início, e geram aviso no sino e no Início
  quando faltam 3 dias ou menos.
- Audiência de processo **trabalhista** (tipo de ação "Trabalhista" ou nº CNJ da Justiça do Trabalho, ex.: 0000000-00.2026.5.18.0000)
  tem destaque em vermelho no Início, no sino, na Agenda, no calendário e no processo, e avisa com 7 dias de antecedência (as outras, 3).
- Link de reunião (Meet, Zoom, Teams) no campo local vira link clicável.
- **Finalizar**: depois da audiência, o jurídico clica em Finalizar e escreve como foi. Esse texto entra no andamento do processo
  com a etiqueta "Audiência", e a audiência sai dos avisos e da lista de próximas. Audiência com data passada e não finalizada
  aparece como "Falta finalizar".
- A Agenda mostra **Audiências encontradas nos andamentos** (ex.: "audiência de conciliação para o dia 23/10/2026 às 10:00")
  para o jurídico adicionar com um clique ou ignorar. Nada entra sozinho.

## Filtro de lojas e regionais

- O botão de lojas no topo abre o filtro: marque uma ou mais **regionais** e/ou uma ou mais **lojas**. Vale para Início,
  Cobrança, Diversos e Agenda, e fica salvo no navegador.
- As regionais vieram da lista "Regionais" enviada pela Densul (db.py, `REGIONAIS`). As filiais, com código e UF, estão em `FILIAIS` (lista de 06/11/2026): toda subida garante que todas existem no cadastro. Cada loja tem a sua regional em **Administração > Lojas**,
  onde o administrador pode trocar (fica no histórico). Loja sem regional aparece em "Sem regional".

## Evolução e linha do tempo (cobranças)

- **Início > Evolução das cobranças**: por mês (até 12 meses), novas cobranças, acordos fechados (status virou "Feito Acordo"),
  finalizadas (status virou "Finalizado") e valor recebido (pagamentos com data). Respeita o filtro de lojas e regionais.
  As cobranças que vieram na importação da planilha não contam como novas. Aparece também no modo visualização.
- **Dentro da cobrança > Linha do tempo**: entrada, autorização, trocas de status, andamentos, audiências, custas e pagamentos,
  do mais recente para o mais antigo. No modo visualização ela já vem aberta.

## Cadastrado na aba errada

- Dentro do processo: **Mover para Cobrança** (ou **Mover para Diversos**). Nada é apagado; o status volta para "sem status"
  (as listas de status das abas são diferentes) e um andamento registra a mudança com o status, tipo de ação e teor antigos.
- Indo para Cobrança, quem não autoriza deixa o processo aguardando a autorização, como num cadastro novo.

## Pedido de baixa de custa (financeiro das lojas)

- Quem não dá baixa direto (link de visualização ou perfil sem o financeiro) vê **Enviar comprovante** nas custas em aberto,
  na Agenda e no processo. Informa o nome e a loja (pelo link), anexa o comprovante (PDF ou foto, até 3) e uma observação.
- A custa fica com a etiqueta "Baixa solicitada". Para o financeiro/administrador aparece no sino, no filtro
  "Baixas para conferir" da Agenda e na custa, com **Confirmar baixa** (custa paga) ou **Recusar** (com motivo, que quem
  enviou vê). Tudo fica no histórico com o nome de quem pediu e quem respondeu.
- Pelo link de visualização essa é a única ação permitida (ROTAS_VISITANTE em app.py); o comprovante enviado não fica
  visível para quem só visualiza.

## Janela do processo

- Resumo fixo no topo (status, loja, código, CNPJ, dívida/acordo/pago, próxima custa e próxima audiência) e abas:
  Dados, Andamentos, Linha do tempo, Custas e audiências, Pagamentos, Anexos e Histórico. A aba escolhida fica lembrada
  enquanto a janela está aberta; no modo visualização abre na Linha do tempo.
- Valores formatam ao sair do campo (34.477,01) e CNPJ/CPF enquanto digita. Só formatação não conta como alteração.
- Alteração não salva: ao tentar fechar (ou trocar de página/fechar o navegador) aparece o aviso com Descartar / Salvar.
  O que estava sendo editado continua lá se lançarem um andamento ou uma custa no meio.

## Perfil e foto

- O perfil fica no rodapé da barra lateral (no celular, continua no topo). Clicando nele: colocar/trocar/remover foto,
  trocar senha e sair. A foto é cortada em quadrado e reduzida para 256 px; fica em PASTA_DADOS/fotos.

## Dívida em mais de uma loja

- Na cobrança, abaixo de Loja: **Dívida em mais de uma loja**. Cada loja recebe o seu valor; a primeira é a loja principal
  e o Valor da dívida passa a ser a soma (campo `processos.rateio`, JSON).
- A cobrança aparece no filtro de qualquer uma das lojas (e para usuários dessas lojas). Com filtro, os totais e o gráfico
  por loja contam só a parte das lojas filtradas. Acordo e valor pago continuam sendo do processo inteiro.
- Na planilha, a coluna Loja mostra "Loja A + Loja B" e o valor total; loja e valor desses processos só mudam pelo BI.

## Pagamentos do cliente (entrada e parcelas)

- Dentro do processo, **Pagamentos do cliente > Lançar pagamento**: data, valor, descrição (Entrada, Parcela 1...) e comprovante.
  Só o financeiro e o administrador lançam ou excluem.
- O **Valor pago** do processo é a soma desses pagamentos e se atualiza sozinho (não é mais digitado à mão).
- O valor pago que já existia antes (da planilha ou digitado) virou um primeiro pagamento "Valor pago lançado antes das parcelas".
- Cada lançamento e exclusão fica no histórico com o novo total.

## Custas e avisos

- O jurídico lança a custa dentro do processo (tipo, vencimento, valor, boleto).
- Custas vencidas, vencendo hoje ou nos próximos 3 dias aparecem no sino, no Início e na aba Custas,
  para todo mundo que enxerga aquela loja (o financeiro de Ananindeua vê as de Ananindeua).
- O financeiro clica em **Marcar paga** e já pode anexar o comprovante na mesma hora (opcional; dá para anexar depois). Na Agenda, o botão abre o processo direto nessa custa.

## Backups

No volume do Railway (`/data/backups`), cada um com `dados.json` (completo) e `planilha.xlsx`:

- **diário**, guardado por 60 dias;
- **antes de cada atualização** do sistema (quando sobe código novo, antes de mexer no banco);
- **antes de importar** planilha e quando o administrador clica em "Fazer backup agora".

Baixe em Administração > Backups. Para voltar um backup (no Shell do serviço no Railway):

```bash
python restaurar.py /data/backups/<arquivo>.zip --confirmar
```

**Código:** antes de cada alteração, a versão em uso é copiada para uma branch `backup/...` no GitHub.
No Railway também dá para voltar a qualquer publicação anterior em Deployments > Redeploy.

## Planilha Jurídico (a original)

- **Atualizar pela planilha** (Administração): clique em **Buscar da planilha do Google** (ou envie o .xlsx). O sistema compara com o que tem e mostra antes o que
  vai entrar: processos novos, custas e links novos, andamentos e campos que mudaram na planilha. Nada é apagado nem duplicado.
  Se o mesmo campo mudou no BI e na planilha, fica o do BI e aparece em "Para conferir". Nº de processo diferente sempre vai
  para conferir. Faz backup antes e guarda a planilha como base para a próxima comparação.
- Trava: o sistema só começa a escrever na planilha depois da primeira atualização buscada do Google e confirmada ("Confirmar e ligar a planilha ao BI").
- Depois disso, o sistema passa a escrever na planilha original (ESPELHO_PLANILHA_ID = id da planilha Jurídico):
  reescreve as abas Cobrança e Processos Diversos cerca de 1 minuto depois de qualquer alteração, com os links do Drive
  (nota e boletos). Cabeçalho, totais, fórmulas e as outras abas ficam como estão.
- **Nos dois sentidos**: a cada minuto o sistema confere a planilha. Se foi editada e está parada há 2 minutos, traz para o BI
  o que mudou desde a última escrita (status, valores, considerações viram andamento, custas novas ou com data trocada,
  valor pago vira pagamento, linhas novas viram processos) e depois reescreve a planilha. No histórico aparece como
  "Planilha Google (última edição: nome)". Mesmo campo mudado nos dois: fica o do BI e registra "Conflito com a planilha".
  Linha apagada na planilha volta (excluir é pelo BI). Desligar: ESPELHO_DOIS_SENTIDOS=0.
- Conta de serviço: bi-juridico@bi-juridico-densul-11041426.iam.gserviceaccount.com (projeto Google Cloud bi-juridico-densul-11041426,
  APIs Sheets e Drive). A chave fica em GOOGLE_CREDENTIALS_JSON no Railway. A planilha precisa estar compartilhada como Editor com esse e-mail.

## Rodar no computador

```bash
pip install -r requirements.txt
cp .env.example .env    # preencha SECRET_KEY e SENHA_PADRAO
python -m flask --app app run
```
