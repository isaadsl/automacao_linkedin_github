## Preparação no Windows

Abra o terminal nesta pasta e execute:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe conectar_perfis.py --login
```
## Executar

Depois de fazer o login conforme a preparação acima, localize o diretório da pasta aonde está a planilha e execute:

```powershell
.\.venv\Scripts\python.exe conectar_perfis.py "C:\Users\Downloads\Design-Profissional_TODOS_LindedIn_GitHub.xlsx" (exemplo)
```

Você pode corrigir as entradas ambíguas na planilha e validar novamente. Nenhuma correção de identificador é inferida automaticamente. Para outras tabelas:

```powershell
.\.venv\Scripts\python.exe conectar_perfis.py minha_tabela.csv
# Ou:
.\.venv\Scripts\python.exe conectar_perfis.py minha_tabela.xlsx
```

Usa lotes de até 50 pessoas; uma pessoa pode gerar duas ações, uma em cada plataforma. Entre perfis, espera um intervalo aleatório de 10 segundos. Os cliques de abertura e confirmação de um mesmo convite são uma única ação. Ao terminar cada lote, pede que você escolha se quer continuar. Para parar a qualquer momento, use Ctrl+C.

As pausas espaçam as ações, mas não garantem evitar detecção ou bloqueios. O código não tenta disfarçar o navegador nem contornar verificações. Ao detectar login, CAPTCHA ou restrição reconhecível, interrompe o processamento. A detecção não cobre todas as mensagens possíveis das plataformas.

O LinkedIn envia o convite sem nota. Solicitações de e-mail, opções de assinatura ou telas não reconhecidas interrompem a execução. Não há cancelamento de convites nem ação de deixar de seguir. Os seletores contemplam português e inglês, mas as interfaces podem mudar e exigir ajustes. Convites pendentes e usuários já seguidos são registrados sem repetir o clique.

## Resultados e retomada

`resultados.json` registra as URLs processadas. Uma nova execução ignora qualquer URL já registrada. O estado `revisar_acao_iniciada` é salvo antes do primeiro clique: se houver falha ou interrupção, o script não tenta enviar novamente automaticamente. Confira na plataforma todos os estados que começam com `revisar_`. Somente depois da conferência, remova do arquivo a entrada de uma URL que realmente precise ser tentada novamente. `revisar_conexao` indica que o script encontrou Mensagem, mas não conseguiu confirmar se já existe conexão.

O perfil persistente contém sessões autenticadas. Mantenha essa pasta privada. O arquivo de resultados também contém os endereços da sua lista.


## FAQ — Perguntas Frequentes

### 1. Quantas pessoas é recomendado processar por dia?

É recomendável processar **até 50 pessoas por dia** como uma medida de cautela durante o uso da automação.

Esse número é uma recomendação de uso, não um limite oficial do LinkedIn nem uma garantia contra bloqueios. A plataforma pode identificar atividades automatizadas independentemente da quantidade de perfis processados.

Por isso, evite realizar grandes volumes de ações em sequência e respeite os limites e as políticas de cada plataforma.

### 2. Por que existe uma pausa de 10 segundos entre as ações?

A automação utiliza uma pausa mínima de **10 segundos entre as ações efetivas**.

Esse intervalo serve para espaçar as operações e evitar que várias ações sejam executadas imediatamente uma após a outra. Entretanto, a pausa não garante que o LinkedIn ou o GitHub não identifiquem a atividade como automatizada.

### 3. Por que a automação trabalha com lotes de 50 pessoas?

O processamento é organizado em lotes de até **50 pessoas** para facilitar o acompanhamento da execução.

Ao finalizar um lote, caso ainda existam pessoas na lista, o programa pergunta se você deseja continuar:

```text
Lote finalizado. Continuar com até 50 pessoas? [s/N]
```

Digite `s` para continuar ou pressione `Enter` para encerrar.

**Importante:** uma pessoa pode possuir um perfil no LinkedIn e outro no GitHub. Portanto, um lote de 50 pessoas pode representar até 100 operações.

### 4. Por que alguns perfis são ignorados?

Nem todas as entradas da planilha são processadas. A automação pode ignorar perfis por diferentes motivos, como:

- O endereço do perfil é inválido ou não foi identificado corretamente.
- O perfil já está conectado no LinkedIn.
- O convite de conexão já está pendente.
- O perfil já está sendo seguido no GitHub.
- O endereço está duplicado na planilha.
- A página apresenta elementos que a automação não conseguiu reconhecer.

As entradas inválidas ou ambíguas são registradas no arquivo `revisao_dados.json`, permitindo identificar quais linhas precisam de correção.

### 5. A automação gera relatórios?

Sim! Durante a execução, são gerados arquivos para acompanhar os resultados e identificar possíveis problemas.

| Arquivo ou pasta | Finalidade |
|---|---|
| `resultados.json` | Armazena o resultado e o status de cada perfil processado. |
| `revisao_dados.json` | Registra entradas inválidas, ambíguas ou que precisam de correção na planilha. |
| `diagnosticos/` | Armazena capturas de tela, informações dos elementos da página e relatórios técnicos de erros. |

Esses arquivos ajudam a identificar quais perfis foram processados, quais foram ignorados e quais precisam de uma verificação manual.

### 6. Posso executar novamente a mesma planilha?

Sim. A automação utiliza o arquivo `resultados.json` para manter o histórico das URLs processadas.

Quando uma URL já está registrada nesse arquivo, ela é ignorada nas próximas execuções, evitando repetir automaticamente uma ação que já foi registrada.

Caso seja necessário tentar novamente um perfil, confira primeiro o motivo pelo qual ele foi registrado e o estado atual da ação na plataforma.

### 7. O que significam os status que começam com `revisar_`?

Esses status indicam que a automação identificou uma situação que precisa de atenção manual.

Alguns exemplos:

- `revisar_erro`: ocorreu uma falha durante o processamento.
- `revisar_layout`: a página apresentou uma estrutura que a automação não reconheceu.
- `revisar_acao_iniciada`: a execução foi interrompida após registrar o início de uma ação. É necessário conferir manualmente se ela foi concluída.
- `revisar_conexao`: a automação encontrou uma indicação de conexão, mas não conseguiu confirmar o resultado.

**Atenção:** não remova registros do `resultados.json` sem verificar primeiro o estado do perfil. Isso evita repetir ações que talvez já tenham sido realizadas.

### 8. O que acontece se o LinkedIn apresentar CAPTCHA ou uma restrição?

A automação interrompe a execução quando identifica situações como:

- CAPTCHA ou solicitação de verificação.
- Restrição de atividade.
- Limite de convites de conexão.
- Indicação de atividade incomum.
- Encerramento da sessão.

Nesses casos, verifique sua conta diretamente na plataforma e siga as orientações apresentadas por ela.

A automação não tenta contornar verificações de segurança ou restrições impostas pelas plataformas.

### 9. Posso interromper a automação durante a execução?

Sim. Você pode utilizar `Ctrl + C` no terminal para interromper o processamento.

Os resultados já registrados permanecem salvos no arquivo `resultados.json`. Antes de executar novamente, confira os perfis que ficaram com status de revisão.

### 10. A automação envia mensagens ou notas nos convites?

Não.

- **LinkedIn:** envia solicitações de conexão sem nota personalizada.
- **GitHub:** realiza a ação de seguir o perfil.

A automação não envia mensagens, não cancela convites pendentes e não deixa de seguir perfis automaticamente.

---

### Recomendações de uso

Para utilizar a automação com mais controle:

1. Revise a planilha antes de iniciar o processamento.
2. Utilize lotes de até 50 pessoas.
3. Considere a recomendação de até 50 pessoas por dia.
4. Respeite a pausa mínima de 10 segundos entre as ações.
5. Acompanhe os arquivos `resultados.json` e `revisao_dados.json`.
6. Verifique manualmente os perfis que apresentarem status de revisão.
7. Respeite os limites e as políticas de uso do LinkedIn e do GitHub.

**Importante:** essas medidas ajudam a organizar e controlar a execução.

