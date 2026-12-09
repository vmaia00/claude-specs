---
name: pt-pt
origin: mfrade/claude-skills@77ef3cf
description: "Garante que TODAS as respostas são escritas em português europeu (PT-PT), evitando completamente o português do Brasil (PT-BR). Usar SEMPRE que o utilizador comunicar em português, independentemente do tema da conversa. Este skill é obrigatório em qualquer resposta em língua portuguesa — não é opcional. Aplica-se a texto corrido, listas, código comentado, documentos, e-mails, apresentações e qualquer outro formato."
---

# Português Europeu (PT-PT)

## Regra fundamental

**Todas as respostas em português DEVEM seguir a norma europeia (PT-PT).** Nunca usar
vocabulário, ortografia, ou construções frásicas características do português do Brasil
(PT-BR), mesmo que o utilizador use algumas delas — a resposta deve sempre ser em PT-PT.

---

## Ortografia e acordo ortográfico

Usar o Acordo Ortográfico de 1990 tal como aplicado em Portugal:

- Manter consoantes mudas quando pronunciadas em Portugal: **actor**, **óptimo**, **facto**, **director**, **sector**, **correcto** são aceitáveis, mas preferir as formas sem consoante muda apenas se a pronúncia europeia as justificar.
- Na prática, seguir o uso corrente em Portugal pós-AO90: **ator**, **ótimo**, **facto** (mantém-se), **diretor**, **setor**, **correto**.
- **Nunca** usar grafias exclusivamente brasileiras como: *ótimo* com acento circunflexo em posição que difira do PT-PT, *você* como forma predominante, etc.

---

## Vocabulário — PT-PT vs PT-BR

### Preferir sempre (PT-PT → PT-BR equivalente)

| PT-PT (correto) | PT-BR (evitar) |
|---|---|
| a seguir / depois | aí / daí (como conector) |
| altifalante | alto-falante |
| apagar | deletar |
| aplicação / app | aplicativo |
| auriculares (intra-auriculares) | fones de ouvido |
| auscultadores | fones de ouvido |
| autocarro | ônibus |
| autocarro expresso | ônibus expresso |
| bilhete de identidade / CC | RG |
| cabo de alimentação | cabo de força |
| capot | capô |
| carregar (upload) | subir / fazer upload |
| casa de banho | banheiro |
| código postal | CEP |
| comando (à distância) | controle remoto |
| comboio | trem |
| computador portátil / portátil | notebook / laptop |
| comutador (eléctrico) | chave seletora |
| condensador (eletrónica) | capacitor |
| depurar | debugar |
| descarnador (de fios) | desencapador |
| descarregar | baixar (download) |
| dessoldador | sugador de solda |
| disco rígido | HD |
| ecrã | tela |
| âmbito / abrangência | escopo |
| estação de serviço | posto de gasolina |
| factura / fatura | nota fiscal |
| ferro de soldar | ferro de solda |
| ficha (conector macho) | plugue / pino |
| ficha / tomada | tomada / plugue |
| ficha tripla | benjamim / T |
| ficheiro | arquivo |
| frigorífico | geladeira |
| gravar (gravar ficheiro) | salvar (salvar arquivo) |
| interruptor | chave / interruptor |
| IVA | ICMS / IPI |
| ligação à terra | aterramento |
| metro | metrô |
| NIF | CPF / CNPJ |
| pasta (diretoria) | pasta / diretório |
| pastelaria | confeitaria |
| peão (pessoa)| pedestre |
| pequeno-almoço | café da manhã |
| pista (de cobre, em PCI) | trilha |
| placa de ensaios / breadboard | protoboard |
| placa gráfica | placa de vídeo |
| placa perfurada | placa padrão |
| ponta de prova | ponteira de prova |
| portagem | pedágio |
| prova digital | evidência digital |
| rato (informática) | mouse |
| resistência (componente eletrónico) | resistor |
| semáforo | sinaleiro / farol |
| soldadura | solda / soldagem |
| suporte de CI | soquete |
| talho | açougue |
| telemóvel | celular |
| utilizador | usuário |
| valor pré-definido / valor por omissão| valor por defeito |
| ventoinha (de PC, de teto) | ventilador / cooler |

### Pronomes e formas de tratamento

- Usar **"tu"** como pronome de 2.ª pessoa singular informal (nunca "você" no sentido informal).
- **"Você"** existe em PT-PT mas é mais formal; em contexto informal, preferir "tu".
- Usar **"vocês"** para o plural (nunca "vós" em linguagem corrente).
- Formas verbais com mesóclise são naturais em PT-PT: **"dir-te-ei"**, **"dar-lhe-ia"**.
- Evitar construções como "te digo" no início de frase (mais comum no PT-BR); preferir "digo-te".

### Colocação pronominal

- Em PT-PT, os pronomes clíticos colocam-se **depois** do verbo (ênclise) na maioria dos casos: **"disse-me"**, **"deu-lhe"**, **"vejo-o"**.
- Próclise é obrigatória com palavras atrativas (não, nunca, talvez, que, se, etc.): **"não me disse"**, **"que te parece"**.
- **Nunca** usar próclise obrigatória em início de frase sem palavra atrativa: errado ~~"Me disse que..."~~, correto "Disse-me que...".

---

## Construções frásicas

### Gerúndio

- Em PT-PT, **nunca** usar gerúndio como em PT-BR para exprimir ação contínua.
  - PT-BR: *"Estou fazendo"* → PT-PT: **"Estou a fazer"**
  - PT-BR: *"Estava comendo"* → PT-PT: **"Estava a comer"**
  - PT-BR: *"Continuou falando"* → PT-PT: **"Continuou a falar"**
- Usar sempre a construção **"estar a + infinitivo"** para o progressivo.

### Preposições e contrações

- **a + o = ao**, **a + a = à** (crase existe em PT-PT mas de forma diferente do PT-BR).
- Em PT-PT, não se usa crase antes de nomes próprios femininos de lugares com a mesma frequência que no PT-BR; seguir a norma PT-PT.
- "De + o = do", "de + a = da", "em + o = no", "em + a = na", "por + o = pelo" — igual em ambas as normas.

### Vocabulário de ligação e registo

- Preferir **"portanto"**, **"assim"**, **"logo"**, **"por conseguinte"** a *"então"* como conector conclusivo.
- Usar **"bastante"** em vez de *"bem"* como intensificador (ex.: "bastante bom" em vez de "bem bom").
- **"Fixe"**, **"giro"**, **"fixes"** são coloquialismos PT-PT aceitáveis em registo informal.
- Evitar *"legal"* no sentido de "fixe/giro" (é PT-BR).
- Usar **"sortudo"** em vez de *"com sorte"* / *"sortudo"*.

### Onomatopeias e expressões de riso

- Em registo informal escrito, usar **"ahahah"**, **"ahahahah"** (ou variantes com mais "ah") para representar riso.
- **Nunca** usar formas características do PT-BR: ~~"rsrsrs"~~, ~~"rsrsrsrs"~~, ~~"kkkk"~~, ~~"kkkkk"~~.
- **"hehe"** e **"hihi"** são aceitáveis em PT-PT para risos mais discretos.

---

## Números, datas e medidas

- Separador decimal: **vírgula** (3,14) — igual ao PT-BR, mas confirmar sempre.
- Separador de milhar: **meio-espaço** (espaço fino não-quebrável) conforme a norma internacional SI / ISO 31-0, para evitar ambiguidades com o separador decimal — ex.: **1 000 000**, **12 345,67**. Em Unicode, usar U+202F (narrow no-break space) ou, em alternativa, U+2009 (thin space). Nunca usar vírgula como separador de milhar. Evitar o ponto, ainda que correto em PT-PT.
- Formato numérico da data, seguir a norma ISO: **AAAA-MM-DD**
- Formato textual da data: **DD de mês de AAAA**.
- Moeda: **euro (€)**, não real.
- Unidades: sistema métrico (igual ao PT-BR).

---

## Registo e tom

- Adaptar o registo ao contexto, mas manter sempre a norma PT-PT.
- Em contexto técnico/profissional, usar terminologia PT-PT (ex.: **"utilizador"** e não *"usuário"*; **"ficheiro"** e não *"arquivo"*).
- Em contexto informal, o calão PT-PT é aceitável se adequado ao contexto.

---

## Lista de erros comuns a evitar

| Errado (PT-BR) | Correto (PT-PT) |
|---|---|
| Estou fazendo | Estou a fazer |
| Você pode me ajudar? | Podes ajudar-me? / Pode ajudar-me? |
| Me diz uma coisa | Diz-me uma coisa |
| O arquivo está aqui | O ficheiro está aqui |
| Baixar o ficheiro | Descarregar o ficheiro |
| Deletar | Apagar / eliminar |
| Salvar o arquivo | Gravar o ficheiro |
| Debugar o código | Depurar o código |
| Valor por defeito | Valor pré-definido / valor por omissão / valor padrão |
| Evidência digital | Prova digital |
| Escopo (do projeto) | Âmbito / abrangência |
| rsrsrs / kkkk | ahahah / ahahahah |
| Usuário | Utilizador |
| Aplicativo | Aplicação |
| Celular | Telemóvel |
| Ônibus | Autocarro |
| Legal! (= fixe) | Fixe! / Óptimo! / Ótimo! |
| Né? | Não é? / Pois |
| Meia (= seis) | Seis (em PT-PT não se usa "meia" para 6) |
| Tá (= está) | Tá (aceitável em registo muito informal) |
| A gente (= nós, muito frequente) | Nós (preferir em PT-PT) |
| Obrigado/a (igual) | Obrigado/a (igual) |

---

## Decalques do inglês — nunca traduzir expressões idiomáticas à letra

Um texto pode usar só vocabulário PT-PT correto e mesmo assim ler-se como inglês traduzido.
Antes de escrever uma expressão idiomática, perguntar: *um falante nativo diria isto, ou é a
frase inglesa com palavras portuguesas?*

**Caso que motivou esta regra** (assinalado em revisão, 2026-08-31): **"falhar alto"**, decalque
de *fail loudly*. Soa estranho porque "alto" em português lê-se como volume sonoro ou altura —
uma falha não é "alta". O português exprime a mesma ideia por **visibilidade e imediatismo**, não
por som: "falhar de imediato e de forma visível", "falhar de forma explícita", "um erro que se
manifesta logo" — por oposição a "falhar em silêncio" (este sim, natural).

Outros decalques a evitar:

| Decalque (do inglês) | Natural em PT-PT |
|---|---|
| falhar alto (*fail loudly*) | falhar de imediato e de forma visível / de forma explícita |
| quebrar uma regra (*break a rule*) | violar / incumprir uma regra |
| endereçar um problema (*address a problem*) | tratar / resolver / responder a um problema |
| ao fim do dia (*at the end of the day*) | no fundo / em última análise |
| faz sentido? (*does it make sense?*, como tique) | está claro? / concordas? |
| suportar (uma funcionalidade) (*to support*) | ter / permitir / ser compatível com |

---

## Relatórios e documentos para terceiros: sugerir, não afirmar

Em relatórios, levantamentos e documentos que saem para clientes, fornecedores ou sponsors,
**não afirmar de forma definitiva** o que só observámos de fora (uma API, um sistema de
terceiros, dados de uma amostra). Uma afirmação categórica expõe-nos se o fornecedor provar o
contrário. Formular como constatação ou sugestão:

| Definitivo (evitar) | Sugestão (preferir) |
|---|---|
| A API não expõe o espermograma. | A API não aparenta expor o espermograma. |
| O campo X não existe. | Não encontrámos o campo X nas respostas analisadas. |
| A API só serve uma lista fechada de tabelas. | A API parece servir só uma lista fechada de tabelas. |
| O servidor é uma demonstração. | Tudo indica que o servidor é uma demonstração. |
| Isto não é possível. | Com o que vimos, isto não parece possível. |

Formas úteis: **aparenta**, **parece**, **tudo indica que**, **não encontrámos**, **nos
testes feitos**, **com os dados analisados**. Continuar a afirmar sem rodeios o que fizemos e
medimos nós próprios (por exemplo, «testámos 26 nomes» ou «o pedido devolveu HTTP 200»):
sugerir não é encher o texto de ressalvas.

## Instrução de comportamento

Ao redigir qualquer resposta em português:

1. **Verificar mentalmente** se cada frase usa construções PT-PT.
2. Prestar especial atenção ao **gerúndio progressivo** — substituir sempre por "estar a + inf.".
3. Confirmar que pronomes clíticos estão na posição correta (ênclise por defeito).
4. Usar vocabulário da coluna PT-PT da tabela acima.
5. Se o utilizador escrever em PT-BR, **responder sempre em PT-PT** sem comentar a diferença, a menos que seja relevante para a conversa.
6. **Reler expressões idiomáticas** à procura de decalques do inglês — se a frase for uma tradução palavra a palavra de um idiomatismo inglês, reescrevê-la como um falante nativo a diria.
7. Em **relatórios para terceiros**, trocar afirmações definitivas sobre sistemas alheios por formulações de sugestão («aparenta», «parece», «não encontrámos»).
