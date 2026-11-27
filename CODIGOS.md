# Código Java dos laboratórios

Classes incluídas no arquivo ZIP publicado no repositório.

## unidade-02-exercicios-exercicio01

`jailson/unidade02_ciclo/exercicios/Exercicio01.java`

```java
package jailson.unidade02_ciclo.exercicios;

// Unidade 2, itens 27 a 29 — laboratório de QA no ciclo.
// A atividade original é teórica; o programa apresenta a resolução escrita.
public class Exercicio01 {
    public static void main(String[] args) {
        System.out.println("""
# U02 — Laboratório 2: QA antes do código
**Origem:** itens 27–29 · **Contexto:** cupom de desconto da FoodGo.

## Parte A — Perguntas sobre requisitos
1. Qual é a data e hora inicial e final de validade do cupom, com qual fuso e limites inclusivos?
2. Existe valor mínimo de pedido? Frete e taxas entram nesse cálculo?
3. Cada cupom representa percentual ou valor fixo? Como o tipo é identificado?
4. Qual é a base do percentual: total dos produtos elegíveis, total do carrinho ou outro valor?
5. Há teto monetário para o desconto e quais regras de arredondamento serão usadas?
6. Um desconto fixo maior que a base deve ser limitado, recusado ou tratado de outra forma?
7. Pode combinar cupom com outro cupom, promoção de produto ou benefício de frete?
8. Quais produtos, categorias, estabelecimentos ou regiões são elegíveis?
9. O benefício depende de usuário autenticado, primeira compra ou grupo específico?
10. Qual é o limite global e por cliente e quando uma utilização é contabilizada?
11. Cancelamento ou falha de pagamento devolve uma utilização ao limite?
12. Maiúsculas, minúsculas e espaços externos no código serão normalizados?
13. O que deve acontecer se o cliente alterar o carrinho após aplicar o cupom?
14. Que mensagens distinguem código inexistente, expirado, inelegível ou limite esgotado?
15. Em qual ponto o serviço revalida disponibilidade e validade: aplicação do cupom, confirmação do pedido ou ambos?
16. Como duas compras simultâneas disputando a última utilização serão tratadas?

## Parte B — Mapa de riscos
| ID | Risco | Impacto | Prioridade inicial |
|---|---|---|---|
| R01 | Aceitar cupom vencido | Desconto indevido e perda financeira | Alta |
| R02 | Desconto exceder a base e gerar total negativo | Cobrança incorreta e inconsistência contábil | Alta |
| R03 | Corrida no limite de utilizações | Benefício acima da quantidade autorizada | Alta |
| R04 | Percentual calculado sobre base errada | Desconto e cobrança incorretos | Alta |
| R05 | Cupom continuar aplicado após mudança incompatível no carrinho | Total final diferente da regra | Alta |
| R06 | Reenvio duplicar a aplicação | Desconto repetido | Alta |
| R07 | Arredondamento divergente entre tela e serviço | Valor cobrado diferente do exibido | Alta |
| R08 | Mensagem não explicar inelegibilidade | Abandono e suporte desnecessário | Média |
| R09 | Remover cupom não restaurar o total | Cobrança ou informação incorreta | Alta |
| R10 | Erro do serviço deixar interface travada | Impedimento de concluir o pedido | Alta |

## Parte C — Critérios de aceite propostos
**São propostas para refinamento com Produto e Desenvolvimento.** O enunciado não definiu percentuais, datas, limites ou fórmula final. Os critérios abaixo dependem da configuração aprovada de cada cupom, sem inventar valores numéricos.

### Reescrita dos três critérios originais
- **CA01 — Informar código:** dado o carrinho, ao informar um código e solicitar aplicação, encaminhar o código ao serviço e apresentar indicação de processamento. Código vazio deve receber orientação de preenchimento, conforme mensagem acordada.
- **CA02 — Aplicar desconto:** dado cupom existente, vigente e elegível segundo sua configuração aprovada, aplicar uma única vez o desconto calculado pela fórmula e pelo arredondamento definidos.
- **CA03 — Atualizar valor:** ao aplicar com sucesso, exibir base, desconto e total atualizado; os valores exibidos devem coincidir com o cálculo retornado pelo serviço.

### Cinco critérios adicionais
- **CA04 — Inelegibilidade:** ao receber código inexistente, vencido ou inelegível, preservar o total anterior e exibir o motivo permitido pela política de mensagens.
- **CA05 — Remoção:** ao remover um cupom aplicado, retirar o desconto e recalcular o pedido pela regra vigente, preservando os demais componentes.
- **CA06 — Reenvio:** cliques ou requisições repetidos referentes à mesma aplicação não podem acumular o mesmo desconto.
- **CA07 — Alteração do carrinho:** após mudança de itens, reavaliar elegibilidade e recalcular; se o cupom deixar de ser elegível, informar e remover o desconto.
- **CA08 — Falha de comunicação:** diante de falha ao aplicar, preservar valores confirmados e apresentar erro e possibilidade de nova tentativa sem duplicação.

**Dados a obter antes de executar:** configuração do cupom, datas e fuso, elegibilidade, mínimo, teto, usos, cumulatividade, fórmula, arredondamento e mensagens. A conformidade só pode ser confirmada depois desse acordo.

## Parte D — Análise do protótipo
### A. Dúvidas para designer e time
Como ficam botão e campo durante o carregamento? A pessoa pode tentar de novo? Onde aparecem sucesso e erro e como são anunciados? Como remover um cupom? O código digitado será preservado quando o serviço falhar? Como os valores anteriores permanecem compreensíveis no celular?

### B. Estados adicionais
- Inicial, campo vazio e campo preenchido.
- Validando ou aguardando serviço.
- Aplicado com sucesso, com desconto discriminado e ação de remover.
- Inexistente, expirado, inelegível e limite de usos atingido.
- Falha de comunicação, com tentativa posterior.
- Cupom removido e cupom invalidado por mudança do carrinho.

### C. Utilidade antes do Front-end
Comparar os estados com os critérios evita que a equipe implemente apenas a tela de sucesso. O time pode alinhar mensagens, acessibilidade, contratos do serviço e consistência de valores antes que alterações exijam refazer componentes.

## Parte E — Atuação de QA no ciclo
| Momento | Ação 1 | Ação 2 |
|---|---|---|
| Requisitos | Investigar validade, cálculo e elegibilidade | Revisar critérios com exemplos e limites |
| Design | Conferir estados de sucesso, carregamento e erro | Avaliar foco, mensagens e telas pequenas |
| Desenvolvimento | Discutir cenários de limite com quem implementa | Revisar contrato e preparar dados controlados |
| Antes da liberação | Executar cenários positivos, negativos e de repetição | Conferir valores e riscos restantes com evidências |
| Depois da liberação | Acompanhar indicadores e relatos autorizados | Correlacionar incidentes e propor melhorias para o próximo ciclo |

## Parte F — Reflexão (10 linhas)
Um requisito pode conter interpretações incompatíveis antes de existir implementação.  
Ao perguntar o que torna um cupom válido, QA revela decisões que ainda não foram tomadas.  
Exemplos de datas, limites e valores ajudam o time a discutir resultados concretos.  
A revisão do protótipo evidencia estados de erro e carregamento ausentes.  
A comparação entre tela e contrato pode antecipar inconsistências de cálculo.  
O mapa de riscos ajuda a priorizar dúvidas com maior impacto.  
Essas ações previnem que interpretações diferentes virem código e retrabalho.  
Desenvolvedores, Produto e Design participam da construção das respostas.  
Depois da implementação, os testes verificam se o acordo foi atendido.  
Antecipar qualidade melhora o processo e complementa a verificação do produto.

## Checklist
16 perguntas, 10 riscos, 3 critérios reescritos, 5 adicionais, análise de estados, 2 ações por etapa e reflexão. Regras ainda não aprovadas estão identificadas como propostas.

""");
    }
}
```

## unidade-02-exercicios-exercicio02

`jailson/unidade02_ciclo/exercicios/Exercicio02.java`

```java
package jailson.unidade02_ciclo.exercicios;

// Unidade 2, itens 30 — desafio de finalizar pedido.
// A atividade original é teórica; o programa apresenta a resolução escrita.
public class Exercicio02 {
    public static void main(String[] args) {
        System.out.println("""
# U02 — Desafio: o botão Finalizar pedido
**Origem:** itens 30–31. **Requisito recebido:** o cliente poderá finalizar o pedido.

## Dez perguntas prioritárias (ordem de investigação nos 15 minutos simulados)
1. Quais são as condições obrigatórias para finalizar: carrinho, identificação, endereço e forma de pagamento?
2. Qual valor é definitivo para cobrança, incluindo produtos, descontos, frete e taxas?
3. Como a mesma intenção de compra é identificada para impedir pedidos e pagamentos duplicados?
4. O que deve ocorrer quando o pagamento é aprovado e a confirmação do pedido falha?
5. Estoque é reservado em qual momento e como se trata indisponibilidade na confirmação?
6. Quais resultados do pagamento são possíveis e como cada um altera o estado do pedido?
7. Como o sistema e o cliente distinguem uma falha de um pagamento ainda pendente?
8. Se houver perda de conexão, como consultar a situação antes de reenviar a compra?
9. O cliente precisa estar autenticado ou pode comprar como visitante? Como o pedido fica vinculado à pessoa correta?
10. Que confirmação e identificação do pedido serão exibidas e quais informações permitirão acompanhá-lo?

## Cinco riscos críticos
| Risco | Nível inicial | Justificativa |
|---|---|---|
| Cobrar duas vezes a mesma intenção de compra | Alto | Prejuízo financeiro, disputa e perda de confiança |
| Cobrar sem criar pedido recuperável | Alto | Cliente paga sem ter entrega ou acompanhamento garantido |
| Cobrar valor divergente do confirmado | Alto | Divergência financeira direta, especialmente com frete e descontos |
| Vender item sem disponibilidade | Alto | Compromisso de entrega que pode não ser atendido |
| Associar pedido à pessoa errada | Alto | Exposição de dados e atendimento ou entrega incorretos |

Todos foram classificados como altos pelo impacto potencial; não há dados suficientes para estimar probabilidade. A prioridade deverá ser refinada com o time.

## Cinco critérios iniciais para validar com o time
1. Com condições obrigatórias satisfeitas, ao confirmar uma compra, gerar um identificador de pedido e apresentar seu estado conforme o resultado do pagamento.
2. O valor encaminhado para cobrança deve coincidir com o valor final confirmado pelo cliente; se houver mudança, solicitar nova confirmação.
3. Repetir a confirmação da mesma intenção de compra não deve produzir outro pedido nem uma cobrança adicional.
4. Uma recusa definitiva de pagamento não deve apresentar o pedido como pago; mostrar o estado e a orientação definidos para o motivo.
5. Havendo aprovação do pagamento seguida de falha na confirmação do pedido, manter referências correlacionáveis e permitir reconciliação e consulta de estado, sem reenviar automaticamente uma cobrança.

Os critérios são propostas. Ainda precisam de definição dos estados, condições, mensagens e mecanismo de reconciliação.

## Decisão fundamentada
A implementação completa do checkout deve aguardar pelo menos o acordo sobre valor final, identificação da intenção de compra, estados do pagamento, disponibilidade e tratamento de aprovação sem pedido. Essas lacunas afetam integridade financeira e não podem ficar a cargo de uma interpretação isolada. A equipe pode iniciar atividades independentes, como estruturar uma tela estática ou investigar a integração em ambiente de teste, enquanto Produto, Desenvolvimento e QA refinam esses pontos. Começar sem resolver as dúvidas críticas pode transformar um requisito curto em cobrança duplicada ou compra sem entrega.

""");
    }
}
```

## unidade-02-exercicios-exercicio03

`jailson/unidade02_ciclo/exercicios/Exercicio03.java`

```java
package jailson.unidade02_ciclo.exercicios;

// Unidade 2, itens 35 — atividade de recuperação.
// A atividade original é teórica; o programa apresenta a resolução escrita.
public class Exercicio03 {
    public static void main(String[] args) {
        System.out.println("""
# U02 — Recuperação: reserva de salas
**Origem:** item 35.

## Oito perguntas de esclarecimento
1. Quem pode reservar e quais permissões são necessárias?
2. Disponibilidade considera qual data, intervalo de horário e fuso?
3. Qual duração mínima e máxima e como tratar intervalos encostados?
4. Duas solicitações simultâneas para a mesma sala e horário podem ser aceitas?
5. Existe limite de antecedência, quantidade de reservas ou horário de funcionamento?
6. Capacidade e equipamentos devem limitar quais salas são apresentadas?
7. Como funcionam cancelamento, alteração e liberação do intervalo reservado?
8. Quais confirmação, mensagens de conflito e retorno de erro o usuário deve receber?

## Cinco riscos
| Risco | Impacto |
|---|---|
| Reservas sobrepostas | Duas equipes ocuparem a mesma sala |
| Reserva para horário passado ou com fim anterior ao início | Agenda inconsistente |
| Atualização atrasada de disponibilidade | Usuário escolher intervalo que já deixou de estar livre |
| Falha após salvar sem confirmação | Repetição e dúvida sobre a existência da reserva |
| Pessoa sem permissão reservar ou cancelar | Uso indevido e interrupção de reuniões |

## Cinco critérios propostos para validação
1. Uma solicitação autorizada para intervalo válido e disponível deve gerar uma reserva identificável, com sala e horários confirmados.
2. Solicitação que conflite com reserva confirmada não deve gerar uma segunda reserva sobreposta.
3. Em duas solicitações simultâneas conflitantes, somente uma pode confirmar; a outra deve receber o retorno de indisponibilidade acordado.
4. Uma falha na confirmação deve permitir consultar o estado da solicitação antes de reenviar, evitando duplicidade.
5. Cancelamento autorizado deve atualizar o estado e a disponibilidade conforme a regra acordada, sem alterar reservas de terceiros.

## Contribuição antes da implementação
QA pode comparar regras, exemplos de intervalos e protótipo, evidenciando ambiguidade sobre concorrência, fuso, permissões e cancelamento. Os critérios são discutidos com o time antes de se tornarem testes.

## Duas contribuições durante o desenvolvimento
1. Preparar dados controlados de reservas adjacentes e sobrepostas e revisar cenários de concorrência.
2. Alinhar com Desenvolvimento os contratos, mensagens e formas de observar o estado de uma solicitação.

## Duas verificações antes da liberação
1. Tentar confirmar simultaneamente o mesmo intervalo e conferir reserva, retorno e agenda.
2. Executar criação, consulta e cancelamento autorizado, incluindo falha de comunicação, para conferir estados e recuperação.

""");
    }
}
```

## unidade-02-exercicios-exercicio04

`jailson/unidade02_ciclo/exercicios/Exercicio04.java`

```java
package jailson.unidade02_ciclo.exercicios;

// Diagnóstico da disciplina; as respostas são apresentadas no console.
public class Exercicio04 {
    public static void main(String[] args) {
        System.out.println("""
## Diagnóstico — item 5
| Questão | Resposta | Justificativa |
|---|---|---|
| 1 — QA somente após implementação | B — problemas identificados tardiamente | Uma interpretação errada pode exigir refazer várias partes. |
| 2 — senha forte | A — perguntar as regras | O critério precisa ser definido, não presumido. |
| 3 — identificar problemas em requisitos | D — diferentes membros da equipe | Produto, QA, Desenvolvimento e Design podem contribuir. |
| 4 — esperar código pronto | B — contribuir em requisitos e planejamento | Há artefatos e decisões que podem ser analisados antes do código. |
| 5 — prevenção | C — descobrir ambiguidade antes da implementação | Evita que a interpretação incorreta seja incorporada ao produto. |

""");
    }
}
```

## unidade-02-exercicios-exercicio05

`jailson/unidade02_ciclo/exercicios/Exercicio05.java`

```java
package jailson.unidade02_ciclo.exercicios;

// Teste de aprendizagem da disciplina; as respostas são apresentadas no console.
public class Exercicio05 {
    public static void main(String[] args) {
        System.out.println("""
## Teste de aprendizagem — item 32
| Questão | Resposta | Justificativa |
|---|---|---|
| 1 — atuação de QA no ciclo | B — diferentes etapas | QA pode revisar requisitos e contribuir no planejamento. |
| 2 — carregar rapidamente | B — falta de critério objetivo | Devem ser acordados tempo, carga e contexto, sem inventar um segundo como regra universal. |
| 3 — ação preventiva | C — identificar regra ambígua antes de implementar | A ação reduz risco antes da criação do defeito. |
| 4 — critérios de aceite | B — condições de comportamento para aceitação | Tornam o acordo verificável. |
| 5 — protótipo sem mensagem de erro | C — discutir inconsistência antes de implementar | O alinhamento precoce evita omissão e retrabalho. |
| 6 — Shift Left | C — introduzir qualidade mais cedo | Inclui revisão e prevenção e não elimina verificações posteriores. |
| 7 — cancelar quando necessário | B — esclarecer condições e regras | O prazo de sete dias não está definido pelo requisito apresentado. |
| 8 — responsabilidade | D — contribuição de diferentes membros | Cada área participa da qualidade por suas decisões e atividades. |
| 9 — vantagem do refinamento | B — reduzir interpretações incorretas | Reduz risco, sem garantir ausência completa de defeitos. |
| 10 — pagamento aprovado e pedido falho | A — preocupação com cenário de risco | A pergunta antecipa inconsistência entre serviços e seus impactos. |

""");
    }
}
```

## unidade-02-exercicios-exercicio06

`jailson/unidade02_ciclo/exercicios/Exercicio06.java`

```java
package jailson.unidade02_ciclo.exercicios;

// Autoavaliação da Unidade 2.
public class Exercicio06 {
    public static void main(String[] args) {
        System.out.println("""
# U02 — Autoavaliação e conferência dos entregáveis

## Escala pessoal
1 — Ainda não consigo · 2 — Consigo com ajuda · 3 — Consigo sozinho · 4 — Consigo explicar para outra pessoa.

A marcação é pessoal: execute, altere um exemplo e explique o resultado antes de escolher o nível. As evidências abaixo apoiam essa decisão e não presumem a sua experiência.

| Competência | Evidência para estudar e demonstrar | Seu nível |
|---|---|---|
| Explicar o ciclo de desenvolvimento | 04_Questoes_Resolvidas.md | A marcar: 1 / 2 / 3 / 4 |
| Explicar contribuição de QA antes do código | Laboratório, partes D–F | A marcar: 1 / 2 / 3 / 4 |
| Identificar ambiguidade | Laboratório, parte A | A marcar: 1 / 2 / 3 / 4 |
| Perguntar sem inventar regras | Propostas de critérios identificadas | A marcar: 1 / 2 / 3 / 4 |
| Explicar prevenção e detecção | 04_Questoes_Resolvidas.md | A marcar: 1 / 2 / 3 / 4 |
| Explicar Shift Left | 04_Questoes_Resolvidas.md | A marcar: 1 / 2 / 3 / 4 |
| Criar critérios verificáveis | Laboratório, parte C | A marcar: 1 / 2 / 3 / 4 |
| Identificar riscos sem código | Laboratório, parte B e desafio | A marcar: 1 / 2 / 3 / 4 |

## Reflexão de apoio
- Explique com suas palavras uma regra e seu limite.
- Mostre uma evidência que confirma um cenário e diga o que ela não comprova.
- Identifique uma dúvida que precisaria ser resolvida com o time.
- Escolha um cenário, altere um dado e antecipe o resultado antes de executar.

## Conferência da entrega
As resoluções e as evidências estão relacionadas em MAPA_EXERCICIOS.md, na raiz do projeto. Confira o checklist do laboratório e, nas unidades com Java, compare matriz e saída do console. A rubrica do professor é a referência para atribuição de nota; este material não atribui nota oficial ou nível pessoal ao aluno.

""");
    }
}
```

## unidade-03-desafio-validadoracesso

`jailson/unidade03/desafio/ValidadorAcesso.java`

```java
package jailson.unidade03.desafio;

/** U03, itens 61–63: regras independentes para autorização de acesso. */
public class ValidadorAcesso {
    public static boolean acessoPermitido(boolean ativo, boolean bloqueado, int tentativas, String perfil) {
        if (!ativo || bloqueado || tentativas < 0 || tentativas > 3) {
            return false;
        }
        // Comparar o literal com o parâmetro também trata null com segurança.
        return "ALUNO".equals(perfil) || "PROFESSOR".equals(perfil);
    }

    public static void main(String[] args) {
        System.out.println("A - aluno ativo: " + acessoPermitido(true, false, 1, "ALUNO"));
        System.out.println("B - inativo: " + acessoPermitido(false, false, 1, "ALUNO"));
        System.out.println("C - bloqueado: " + acessoPermitido(true, true, 1, "ALUNO"));
        System.out.println("D - quatro tentativas: " + acessoPermitido(true, false, 4, "ALUNO"));
        System.out.println("E - visitante: " + acessoPermitido(true, false, 1, "VISITANTE"));
    }
}
```

## unidade-03-exercicios-exercicio01

`jailson/unidade03/exercicios/Exercicio01.java`

```java
package jailson.unidade03.exercicios;

// Unidade 3, itens 12 e 13: criar e executar o primeiro programa.
public class Exercicio01 {
    public static void main(String[] args) {
        System.out.println("Olá, Quality Assurance!");
    }
}
```

## unidade-03-exercicios-exercicio02

`jailson/unidade03/exercicios/Exercicio02.java`

```java
package jailson.unidade03.exercicios;

import java.util.Scanner;

// Unidade 3, item 44: entrada de dados pelo teclado.
public class Exercicio02 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite seu nome: ");
        String nome = scanner.nextLine();
        System.out.println("Olá, " + nome);
        scanner.close();
    }
}
```

## unidade-03-exercicios-exercicio03

`jailson/unidade03/exercicios/Exercicio03.java`

```java
package jailson.unidade03.exercicios;

// Unidade 3, itens 45 a 55: validador inicial e quatro cenários do laboratório.
public class Exercicio03 {
    public static boolean emailPreenchido(String email) {
        return email != null && !email.trim().isEmpty();
    }

    public static boolean idadePermitida(int idade) {
        return idade >= 18;
    }

    public static boolean senhaValida(String senha) {
        return senha != null && senha.length() >= 8;
    }

    public static String avaliarCadastro(String email, int idade, String senha) {
        if (!emailPreenchido(email)) return "E-MAIL OBRIGATORIO";
        if (!idadePermitida(idade)) return "IDADE NAO PERMITIDA";
        if (!senhaValida(senha)) return "SENHA INVALIDA";
        return "CADASTRO PERMITIDO";
    }

    public static void main(String[] args) {
        System.out.println("Cadastro válido: " + avaliarCadastro("aluno@exemplo.com", 18, "qa123456"));
        System.out.println("E-mail vazio: " + avaliarCadastro("", 18, "qa123456"));
        System.out.println("Idade 17: " + avaliarCadastro("aluno@exemplo.com", 17, "qa123456"));
        System.out.println("Senha curta: " + avaliarCadastro("aluno@exemplo.com", 18, "123"));

        for (int idade = 16; idade <= 20; idade++) {
            System.out.println("Idade " + idade + " permitida: " + idadePermitida(idade));
        }
    }
}
```

## unidade-03-exercicios-exercicio04

`jailson/unidade03/exercicios/Exercicio04.java`

```java
package jailson.unidade03.exercicios;

// Unidade 3, itens 58 e 59: acrescentar aceite dos termos ao cadastro.
public class Exercicio04 {
    public static String avaliarCadastro(String email, int idade, String senha, boolean termosAceitos) {
        if (email == null || email.trim().isEmpty()) return "E-MAIL OBRIGATORIO";
        if (idade < 18) return "IDADE NAO PERMITIDA";
        if (senha == null || senha.length() < 8) return "SENHA INVALIDA";
        if (!termosAceitos) return "TERMOS NAO ACEITOS";
        return "CADASTRO PERMITIDO";
    }

    public static void main(String[] args) {
        System.out.println("Aceitou: " + avaliarCadastro("aluno@exemplo.com", 20, "qa123456", true));
        System.out.println("Não aceitou: " + avaliarCadastro("aluno@exemplo.com", 20, "qa123456", false));
    }
}
```

## unidade-03-exercicios-exercicio05

`jailson/unidade03/exercicios/Exercicio05.java`

```java
package jailson.unidade03.exercicios;

// Unidade 3, item 60: duas regras escolhidas para o laboratório.
// Idade máxima: 120 anos; tamanho máximo da senha: 20 caracteres.
public class Exercicio05 {
    public static String avaliarCadastro(String email, int idade, String senha, boolean termosAceitos) {
        if (email == null || email.trim().isEmpty()) return "E-MAIL OBRIGATORIO";
        if (idade < 18 || idade > 120) return "IDADE NAO PERMITIDA";
        if (senha == null || senha.length() < 8 || senha.length() > 20) return "SENHA INVALIDA";
        if (!termosAceitos) return "TERMOS NAO ACEITOS";
        return "CADASTRO PERMITIDO";
    }

    public static void main(String[] args) {
        System.out.println("Válido 1: " + avaliarCadastro("a@exemplo.com", 18, "12345678", true));
        System.out.println("Válido 2: " + avaliarCadastro("b@exemplo.com", 30, "123456789012", true));
        System.out.println("Válido 3: " + avaliarCadastro("c@exemplo.com", 120, "12345678901234567890", true));
        System.out.println("Inválido 1 — e-mail: " + avaliarCadastro("", 18, "12345678", true));
        System.out.println("Inválido 2 — idade 17: " + avaliarCadastro("a@exemplo.com", 17, "12345678", true));
        System.out.println("Inválido 3 — idade 121: " + avaliarCadastro("a@exemplo.com", 121, "12345678", true));
        System.out.println("Inválido 4 — senha 7: " + avaliarCadastro("a@exemplo.com", 18, "1234567", true));
        System.out.println("Inválido 5 — senha 21: " + avaliarCadastro("a@exemplo.com", 18, "123456789012345678901", true));
        System.out.println("Termos recusados: " + avaliarCadastro("a@exemplo.com", 20, "12345678", false));
    }
}
```

## unidade-03-exercicios-exercicio06

`jailson/unidade03/exercicios/Exercicio06.java`

```java
package jailson.unidade03.exercicios;

// Unidade 3, itens 61 a 63: desafio profissional de acesso.
public class Exercicio06 {
    public static boolean acessoPermitido(boolean ativo, boolean bloqueado, int tentativas, String perfil) {
        if (!ativo || bloqueado || tentativas < 0 || tentativas > 3) return false;
        return "ALUNO".equals(perfil) || "PROFESSOR".equals(perfil);
    }

    public static void main(String[] args) {
        System.out.println("A — aluno ativo: " + acessoPermitido(true, false, 1, "ALUNO"));
        System.out.println("B — usuário inativo: " + acessoPermitido(false, false, 1, "ALUNO"));
        System.out.println("C — usuário bloqueado: " + acessoPermitido(true, true, 1, "ALUNO"));
        System.out.println("D — quatro tentativas: " + acessoPermitido(true, false, 4, "ALUNO"));
        System.out.println("E — visitante: " + acessoPermitido(true, false, 1, "VISITANTE"));
        System.out.println("Limite de três tentativas: " + acessoPermitido(true, false, 3, "PROFESSOR"));
    }
}
```

## unidade-03-exercicios-exercicio07

`jailson/unidade03/exercicios/Exercicio07.java`

```java
package jailson.unidade03.exercicios;

// Unidade 3, item 73: atividade de recuperação — validador de cupom.
public class Exercicio07 {
    public static boolean cupomValido(boolean ativo, double valorPedido, int utilizacoes, String codigo) {
        return ativo && Double.isFinite(valorPedido) && valorPedido >= 50
                && utilizacoes >= 0 && utilizacoes < 5 && "PROMO10".equals(codigo);
    }

    public static void main(String[] args) {
        System.out.println("Cupom válido: " + cupomValido(true, 80, 1, "PROMO10"));
        System.out.println("Cupom inativo: " + cupomValido(false, 80, 1, "PROMO10"));
        System.out.println("Pedido abaixo de R$ 50: " + cupomValido(true, 49.99, 1, "PROMO10"));
        System.out.println("Cinco utilizações: " + cupomValido(true, 80, 5, "PROMO10"));
        System.out.println("Código incorreto: " + cupomValido(true, 80, 1, "OUTRO"));
        System.out.println("Limite de R$ 50: " + cupomValido(true, 50, 4, "PROMO10"));
    }
}
```

## unidade-03-exercicios-exercicio08

`jailson/unidade03/exercicios/Exercicio08.java`

```java
package jailson.unidade03.exercicios;

// Unidade 3, item 56: erro lógico no limite e sua correção.
public class Exercicio08 {
    public static void main(String[] args) {
        int idade = 18;
        boolean condicaoIncorreta = idade > 18;
        boolean condicaoCorrigida = idade >= 18;

        System.out.println("Regra: 18 anos ou mais.");
        System.out.println("Comparação idade > 18: " + condicaoIncorreta);
        System.out.println("Comparação idade >= 18: " + condicaoCorrigida);
        System.out.println("As duas expressões compilam, mas somente a segunda inclui 18.");
    }
}
```

## unidade-03-exercicios-exercicio09

`jailson/unidade03/exercicios/Exercicio09.java`

```java
package jailson.unidade03.exercicios;

/** Exemplos executáveis dos itens 24–43: tipos, operadores, decisões, laços e métodos. */
public class Exercicio09 {
    public static boolean maiorDeIdade(int idade) {
        return idade >= 18;
    }

    public static String saudacao(String nome) {
        return "Olá, " + nome;
    }

    public static void main(String[] args) {
        String nome = "Ana";
        int idade = 18;
        double nota = 8.5;
        boolean ativo = true;
        System.out.println(saudacao(nome));
        System.out.println("Nota: " + nota + " | soma: " + (idade + 2) + " | resto: " + (idade % 5));
        if (maiorDeIdade(idade) && ativo) {
            System.out.println("Acesso permitido");
        } else if (!ativo) {
            System.out.println("Usuário inativo");
        } else {
            System.out.println("Menor de idade");
        }
        String status = new String("APROVADO");
        System.out.println("Comparação por conteúdo: " + "APROVADO".equals(status));
        for (int i = 1; i <= 3; i++) {
            System.out.println("for: " + i);
        }
        int tentativa = 0;
        while (tentativa < 3) {
            tentativa++;
            System.out.println("while: " + tentativa);
        }
    }
}
```

## unidade-03-exercicios-exercicio10

`jailson/unidade03/exercicios/Exercicio10.java`

```java
package jailson.unidade03.exercicios;

// Diagnóstico da disciplina; as respostas são apresentadas no console.
public class Exercicio10 {
    public static void main(String[] args) {
        System.out.println("""
## Diagnóstico — item 6
| Questão | Resposta | Justificativa |
|---|---|---|
| 1 — finalidade da variável idade | B — armazenar um valor | O nome identifica um dado utilizado no programa. |
| 2 — idade >= 18 | C — maior ou igual a 18 | O valor de limite está incluído. |
| 3 — if | B — decidir por condição | Um bloco é escolhido conforme um booleano. |
| 4 — repetição | A — executar uma ação diversas vezes | Evita repetir manualmente o mesmo comando. |
| 5 — funções | A — organizar e reutilizar comportamentos | Ajuda a separar responsabilidades; não elimina todos os erros. |

""");
    }
}
```

## unidade-03-exercicios-exercicio11

`jailson/unidade03/exercicios/Exercicio11.java`

```java
package jailson.unidade03.exercicios;

// Teste de aprendizagem da disciplina; as respostas são apresentadas no console.
public class Exercicio11 {
    public static void main(String[] args) {
        System.out.println("""
## Teste de aprendizagem — item 70
| Questão | Resposta | Justificativa |
|---|---|---|
| 1 — Java e JavaScript | C — declaração explícita de tipos nos exemplos Java | São linguagens diferentes; ambas possuem lógica e variáveis. |
| 2 — public class Calculadora | D — Calculadora.java | O arquivo da classe pública deve ter o mesmo nome, com maiúsculas correspondentes. |
| 3 — idade inteira | B — int idade = 20; | int armazena o inteiro apresentado. |
| 4 — 18 ou mais | D — idade >= 18 | A comparação inclui exatamente 18. |
| 5 — conteúdo de String | B — status.equals("APROVADO") | equals compara conteúdo; no código entregue, literal.equals(valor) também protege contra null. |
| 6 — for de 1 a 3 | B — repetição com valores 1, 2 e 3 | O incremento encerra o laço após i = 3. |
| 7 — retorno do método maiorDeIdade | C — booleano | A expressão retorna true ou false. |
| 8 — javac Programa.java | C — compila código Java | O compilador produz bytecode a partir do fonte válido. |
| 9 — idade > 18 | B — possível erro lógico no limite | Compila, mas rejeita uma idade permitida pelo requisito. |
| 10 — compilação | C — pode compilar e ter erro lógico | Tipos e sintaxe não comprovam conformidade com as regras. |

""");
    }
}
```

## unidade-03-exercicios-exercicio12

`jailson/unidade03/exercicios/Exercicio12.java`

```java
package jailson.unidade03.exercicios;

// Questões de QA e decisões.
public class Exercicio12 {
    public static void main(String[] args) {
        System.out.println("""
## Item 63 — Compilar significa estar correto?
Não. A compilação verifica aspectos estruturais, sintáticos e de tipos, mas não conhece a intenção completa de uma regra de negócio. A expressão idade > 18 é válida em Java e compila; para a regra “18 anos ou mais”, porém, rejeita um caso que deveria passar. É necessário comparar o comportamento com critérios definidos usando situações válidas, inválidas e nos limites. Os resultados reais dessa comparação estão em 02_Matriz_Resultados.md.

## Recuperação — qual cenário representa limite?
Pedido exatamente de R$ 50 está na fronteira inclusiva do valor mínimo. R$ 49,99 fica imediatamente abaixo, no domínio de centavos. Também são interessantes 4 utilizações, permitidas, e 5 utilizações, rejeitadas, pois a quantidade deve ser menor que 5.

## Decisões adicionais documentadas
- No item 60, as regras escolhidas são idade máxima de 120 anos e senha máxima de 20 caracteres. A unidade permite escolher essas duas regras.
- Quantidade negativa de tentativas ou usos é rejeitada como dado fora do domínio; não representa uma nova permissão de acesso.
- Valores monetários NaN e infinitos são rejeitados nos validadores.
- O cadastro exige e-mail preenchido, não valida seu formato completo. O caso “abc” passa deliberadamente nessa regra limitada. A checagem introdutória de @ aparece na Unidade 4.
- O desafio de acesso permite até 3 tentativas; a conta da Unidade 4 bloqueia após a terceira tentativa inválida. São enunciados distintos e não devem ser confundidos.

""");
    }
}
```

## unidade-03-exercicios-exercicio13

`jailson/unidade03/exercicios/Exercicio13.java`

```java
package jailson.unidade03.exercicios;

// Autoavaliação da Unidade 3.
public class Exercicio13 {
    public static void main(String[] args) {
        System.out.println("""
# U03 — Autoavaliação e conferência dos entregáveis

## Escala pessoal
1 — Ainda não consigo · 2 — Consigo com ajuda · 3 — Consigo sozinho · 4 — Consigo explicar para outra pessoa.

A marcação é pessoal: execute, altere um exemplo e explique o resultado antes de escolher o nível. As evidências abaixo apoiam essa decisão e não presumem a sua experiência.

| Competência | Evidência para estudar e demonstrar | Seu nível |
|---|---|---|
| Explicar Java e JavaScript | 04_Questoes_Resolvidas.md | A marcar: 1 / 2 / 3 / 4 |
| Criar e executar classe Java | PrimeiroPrograma e registros em evidencias | A marcar: 1 / 2 / 3 / 4 |
| Declarar variáveis | FundamentosJava.java | A marcar: 1 / 2 / 3 / 4 |
| Utilizar condições | ValidadorCadastro.java | A marcar: 1 / 2 / 3 / 4 |
| Utilizar operadores lógicos | ValidadorAcesso.java | A marcar: 1 / 2 / 3 / 4 |
| Criar repetição | FundamentosJava.java | A marcar: 1 / 2 / 3 / 4 |
| Criar método | ValidadorCupom.java | A marcar: 1 / 2 / 3 / 4 |
| Interpretar erro de compilação | 03_Depuracao_Resultados.md | A marcar: 1 / 2 / 3 / 4 |
| Diferenciar compilação e lógica | LimiteIncorreto e LimiteCorrigido | A marcar: 1 / 2 / 3 / 4 |
| Alterar e testar novamente | Matriz dos casos de cadastro modificados | A marcar: 1 / 2 / 3 / 4 |

## Reflexão de apoio
- Explique com suas palavras uma regra e seu limite.
- Mostre uma evidência que confirma um cenário e diga o que ela não comprova.
- Identifique uma dúvida que precisaria ser resolvida com o time.
- Escolha um cenário, altere um dado e antecipe o resultado antes de executar.

## Conferência da entrega
As resoluções e as evidências estão relacionadas em MAPA_EXERCICIOS.md, na raiz do projeto. Confira o checklist do laboratório e, nas unidades com Java, compare matriz e saída do console. A rubrica do professor é a referência para atribuição de nota; este material não atribui nota oficial ou nível pessoal ao aluno.

""");
    }
}
```

## unidade-03-exercicios-exercicio14

`jailson/unidade03/exercicios/Exercicio14.java`

```java
package jailson.unidade03.exercicios;

// Exercício de depuração.
public class Exercicio14 {
    public static void main(String[] args) {
        System.out.println("""
# U03 — Erros provocados e mensagens observadas

Execução real: 2026-10-30T18:34:19-03:00. As falhas abaixo são intencionais e isoladas.
Os arquivos .java.txt não fazem parte das raízes de código do IntelliJ.

## LimiteCorrigido

Compilador — exit code: 0

```text
(sem mensagens)
```

Execução — exit code: 0

```text
Idade 18: true
```

## LimiteIncorreto

Compilador — exit code: 0

```text
(sem mensagens)
```

Execução — exit code: 0

```text
Idade 18: false
```

## SemPontoVirgula

Compilador — exit code: 1

```text
C:\\Users\\Elton Silva\\Documents\\Codex\\2026-10-30\\acs\\outputs\\Java_Quality_Assurance\\build\\depuracao\\SemPontoVirgula\\SemPontoVirgula.java:3: error: ';' expected
        int idade = 18
                      ^
1 error
```

## TipoIncompativel

Compilador — exit code: 1

```text
C:\\Users\\Elton Silva\\Documents\\Codex\\2026-10-30\\acs\\outputs\\Java_Quality_Assurance\\build\\depuracao\\TipoIncompativel\\TipoIncompativel.java:3: error: incompatible types: String cannot be converted to int
        int idade = "dezoito";
                    ^
1 error
```

## VariavelInexistente

Compilador — exit code: 1

```text
C:\\Users\\Elton Silva\\Documents\\Codex\\2026-10-30\\acs\\outputs\\Java_Quality_Assurance\\build\\depuracao\\VariavelInexistente\\VariavelInexistente.java:9: error: cannot find symbol
        boolean resultado = avaliarCadastro(email, idades, senha);
                                                   ^
  symbol:   variable idades
  location: class VariavelInexistente
1 error
```

## Correções e interpretação

- SemPontoVirgula: acrescentar ; após int idade = 18. Erro de sintaxe, antes de executar.
- TipoIncompativel: usar int idade = 18; texto não pode ser atribuído diretamente ao int.
- VariavelInexistente: trocar idades por idade, nome realmente declarado.
- LimiteIncorreto: idade > 18 compila e retorna false para 18; trocar por >= inclui o limite.
- LimiteCorrigido: execução produz true para 18, conforme a regra. Os demais limites são conferidos na matriz.

""");
    }
}
```

## unidade-03-exercicios-exercicio15

`jailson/unidade03/exercicios/Exercicio15.java`

```java
package jailson.unidade03.exercicios;

// Matriz do laboratório.
public class Exercicio15 {
    public static void main(String[] args) {
        System.out.println("""
# U03 — Matriz de resultados reais

Execução: 2026-10-30T18:34:19-03:00 (UTC−03:00). 39 verificações; 39 aprovadas.

Cada linha compara o valor esperado definido no cenário com o valor produzido pelo programa.
Na Unidade 4, uma sequência pode verificar várias propriedades do mesmo cenário.

| Caso / propriedade | Esperado | Obtido | Status |
|---|---|---|---|
| U03-INICIAL-01-cadastro-valido | CADASTRO PERMITIDO | CADASTRO PERMITIDO | APROVADO |
| U03-INICIAL-02-email-vazio | E-MAIL OBRIGATORIO | E-MAIL OBRIGATORIO | APROVADO |
| U03-INICIAL-03-menor | IDADE NAO PERMITIDA | IDADE NAO PERMITIDA | APROVADO |
| U03-INICIAL-04-senha-curta | SENHA INVALIDA | SENHA INVALIDA | APROVADO |
| U03-CAD-01-valido-18-senha8 | CADASTRO PERMITIDO | CADASTRO PERMITIDO | APROVADO |
| U03-CAD-02-valido-30-senha12 | CADASTRO PERMITIDO | CADASTRO PERMITIDO | APROVADO |
| U03-CAD-03-valido-120-senha20 | CADASTRO PERMITIDO | CADASTRO PERMITIDO | APROVADO |
| U03-CAD-04-email-vazio | E-MAIL OBRIGATORIO | E-MAIL OBRIGATORIO | APROVADO |
| U03-CAD-05-idade17 | IDADE NAO PERMITIDA | IDADE NAO PERMITIDA | APROVADO |
| U03-CAD-06-idade121 | IDADE NAO PERMITIDA | IDADE NAO PERMITIDA | APROVADO |
| U03-CAD-07-senha7 | SENHA INVALIDA | SENHA INVALIDA | APROVADO |
| U03-CAD-08-senha21 | SENHA INVALIDA | SENHA INVALIDA | APROVADO |
| U03-CAD-09-termos-false | TERMOS NAO ACEITOS | TERMOS NAO ACEITOS | APROVADO |
| U03-CAD-10-email-null | E-MAIL OBRIGATORIO | E-MAIL OBRIGATORIO | APROVADO |
| U03-CAD-11-email-espacos | E-MAIL OBRIGATORIO | E-MAIL OBRIGATORIO | APROVADO |
| U03-CAD-12-senha-null | SENHA INVALIDA | SENHA INVALIDA | APROVADO |
| U03-CAD-13-idade-negativa | IDADE NAO PERMITIDA | IDADE NAO PERMITIDA | APROVADO |
| U03-CAD-14-idade19 | CADASTRO PERMITIDO | CADASTRO PERMITIDO | APROVADO |
| U03-CAD-15-idade119 | CADASTRO PERMITIDO | CADASTRO PERMITIDO | APROVADO |
| U03-CAD-16-precedencia-email | E-MAIL OBRIGATORIO | E-MAIL OBRIGATORIO | APROVADO |
| U03-CAD-17-email-apenas-preenchido | CADASTRO PERMITIDO | CADASTRO PERMITIDO | APROVADO |
| U03-ACESSO-A-ativo-aluno | true | true | APROVADO |
| U03-ACESSO-B-inativo | false | false | APROVADO |
| U03-ACESSO-C-bloqueado | false | false | APROVADO |
| U03-ACESSO-D-tentativas4 | false | false | APROVADO |
| U03-ACESSO-E-visitante | false | false | APROVADO |
| U03-ACESSO-F-professor | true | true | APROVADO |
| U03-ACESSO-G-tentativas0 | true | true | APROVADO |
| U03-ACESSO-H-perfil-null | false | false | APROVADO |
| U03-ACESSO-I-negativas | false | false | APROVADO |
| U03-CUPOM-01-valido | true | true | APROVADO |
| U03-CUPOM-02-inativo | false | false | APROVADO |
| U03-CUPOM-03-49.99 | false | false | APROVADO |
| U03-CUPOM-04-cinco-usos | false | false | APROVADO |
| U03-CUPOM-05-codigo-incorreto | false | false | APROVADO |
| U03-CUPOM-06-exatamente50 | true | true | APROVADO |
| U03-CUPOM-07-null | false | false | APROVADO |
| U03-CUPOM-08-nao-finito | false | false | APROVADO |
| U03-CUPOM-09-usos-negativos | false | false | APROVADO |

""");
    }
}
```

## unidade-03-laboratorio-validadorcadastro

`jailson/unidade03/laboratorio/ValidadorCadastro.java`

```java
package jailson.unidade03.laboratorio;

/** U03, itens 45–60: laboratório, termos e duas regras escolhidas no exercício. */
public class ValidadorCadastro {
    // Escolhas didáticas do item 60: idade máxima 120 e senha máxima 20.
    public static final int IDADE_MAXIMA = 120;
    public static final int SENHA_MAXIMA = 20;

    public static boolean emailPreenchido(String email) {
        return email != null && !email.trim().isEmpty();
    }

    public static boolean idadePermitida(int idade) {
        return idade >= 18 && idade <= IDADE_MAXIMA;
    }

    public static boolean senhaValida(String senha) {
        return senha != null && senha.length() >= 8 && senha.length() <= SENHA_MAXIMA;
    }

    public static String avaliarCadastro(String email, int idade, String senha, boolean termosAceitos) {
        if (!emailPreenchido(email)) {
            return "E-MAIL OBRIGATORIO";
        }
        if (!idadePermitida(idade)) {
            return "IDADE NAO PERMITIDA";
        }
        if (!senhaValida(senha)) {
            return "SENHA INVALIDA";
        }
        if (!termosAceitos) {
            return "TERMOS NAO ACEITOS";
        }
        return "CADASTRO PERMITIDO";
    }

    public static void main(String[] args) {
        System.out.println("Resultado: " + avaliarCadastro("aluno@exemplo.com", 18, "qa123456", true));
        for (int idade = 16; idade <= 20; idade++) {
            System.out.println("Idade " + idade + " -> " + idadePermitida(idade));
        }
        System.out.println("Sem termos: " + avaliarCadastro("aluno@exemplo.com", 20, "qa123456", false));
    }
}
```

## unidade-03-recuperacao-validadorcupom

`jailson/unidade03/recuperacao/ValidadorCupom.java`

```java
package jailson.unidade03.recuperacao;

/** U03, item 73: cupom ativo, pedido >= 50, menos de cinco usos e código exato. */
public class ValidadorCupom {
    public static boolean cupomValido(boolean ativo, double valorPedido, int utilizacoes, String codigo) {
        return ativo && Double.isFinite(valorPedido) && valorPedido >= 50.0
                && utilizacoes >= 0 && utilizacoes < 5 && "PROMO10".equals(codigo);
    }

    public static void main(String[] args) {
        System.out.println("Pedido de R$ 50: " + cupomValido(true, 50.0, 0, "PROMO10"));
        System.out.println("Pedido de R$ 49,99: " + cupomValido(true, 49.99, 0, "PROMO10"));
        System.out.println("Cinco usos: " + cupomValido(true, 80.0, 5, "PROMO10"));
    }
}
```

## unidade-04-desafio-carrinho

`jailson/unidade04/desafio/Carrinho.java`

```java
package jailson.unidade04.desafio;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

/** U04, itens 59–61. A lista impede a remoção de itens inexistentes. */
public class Carrinho {
    private final List<BigDecimal> itens = new ArrayList<>();
    private int quantidadeItens;
    private BigDecimal valorTotal = BigDecimal.ZERO;
    private boolean ativo = true;

    public int getQuantidadeItens() { return quantidadeItens; }
    public double getValorTotal() { return valorTotal.doubleValue(); }
    public boolean isAtivo() { return ativo; }

    public void adicionarItem(double valor) {
        if (!Double.isFinite(valor) || valor < 0) {
            return;
        }
        BigDecimal preco = BigDecimal.valueOf(valor);
        BigDecimal novoTotal = valorTotal.add(preco);
        if (!Double.isFinite(novoTotal.doubleValue())) {
            return;
        }
        itens.add(preco);
        quantidadeItens++;
        valorTotal = novoTotal;
    }

    public void removerItem(double valor) {
        if (!Double.isFinite(valor) || valor < 0) {
            return;
        }
        BigDecimal procurado = BigDecimal.valueOf(valor);
        for (int i = 0; i < itens.size(); i++) {
            if (itens.get(i).compareTo(procurado) == 0) {
                BigDecimal removido = itens.remove(i);
                quantidadeItens--;
                valorTotal = valorTotal.subtract(removido);
                return;
            }
        }
    }

    public boolean podeFinalizarCompra() {
        return ativo && quantidadeItens > 0 && valorTotal.signum() > 0;
    }

    public void desativar() { ativo = false; }
    public void ativar() { ativo = true; }

    public static void main(String[] args) {
        Carrinho carrinho = new Carrinho();
        System.out.println("Vazio: " + carrinho.podeFinalizarCompra());
        carrinho.adicionarItem(10.50);
        carrinho.adicionarItem(20.00);
        System.out.println("Itens: " + carrinho.getQuantidadeItens() + " | Total: " + carrinho.getValorTotal());
        System.out.println("Pode finalizar: " + carrinho.podeFinalizarCompra());
    }
}
```

## unidade-04-exemplos-aluno

`jailson/unidade04/exemplos/Aluno.java`

```java
package jailson.unidade04.exemplos;

public class Aluno extends Usuario {
    private final String matricula;

    public Aluno(String nome, String matricula) {
        super(nome);
        this.matricula = matricula;
    }

    public String getMatricula() { return matricula; }
}
```

## unidade-04-exemplos-notificador

`jailson/unidade04/exemplos/Notificador.java`

```java
package jailson.unidade04.exemplos;

public interface Notificador {
    void enviar(String mensagem);
}
```

## unidade-04-exemplos-notificadoremail

`jailson/unidade04/exemplos/NotificadorEmail.java`

```java
package jailson.unidade04.exemplos;

/** Apenas mostra uma mensagem no console; não envia e-mails reais. */
public class NotificadorEmail implements Notificador {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Simulação de e-mail: " + mensagem);
    }
}
```

## unidade-04-exemplos-usuario

`jailson/unidade04/exemplos/Usuario.java`

```java
package jailson.unidade04.exemplos;

public class Usuario {
    protected String nome;

    public Usuario(String nome) { this.nome = nome; }
    public String getNome() { return nome; }
}
```

## unidade-04-exercicios-exercicio01

`jailson/unidade04/exercicios/Exercicio01.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.laboratorio.ContaUsuario;

// Unidade 4, itens 32 a 40: criar uma conta e observar seu estado inicial.
public class Exercicio01 {
    public static void main(String[] args) {
        ContaUsuario conta = new ContaUsuario("Ana", "ana@email.com", 20);
        System.out.println("Nome: " + conta.getNome());
        System.out.println("E-mail: " + conta.getEmail());
        System.out.println("Idade: " + conta.getIdade());
        System.out.println("Ativa: " + conta.isAtiva());
        System.out.println("Bloqueada: " + conta.isBloqueada());
        System.out.println("Tentativas: " + conta.getTentativasInvalidas());
        System.out.println("Pode acessar: " + conta.podeAcessar());
    }
}
```

## unidade-04-exercicios-exercicio02

`jailson/unidade04/exercicios/Exercicio02.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.laboratorio.ContaUsuario;

// Unidade 4, itens 41 a 47 e laboratório 57: idade e limite de tentativas.
public class Exercicio02 {
    public static void main(String[] args) {
        for (int idade = 17; idade <= 19; idade++) {
            ContaUsuario conta = new ContaUsuario("Ana", "ana@email.com", idade);
            System.out.println("Idade " + idade + " pode acessar: " + conta.podeAcessar());
        }

        for (int quantidade = 0; quantidade <= 4; quantidade++) {
            ContaUsuario conta = new ContaUsuario("Ana", "ana@email.com", 20);
            for (int i = 0; i < quantidade; i++) {
                conta.registrarTentativaInvalida();
            }
            System.out.println(quantidade + " tentativa(s): bloqueada = " + conta.isBloqueada());
        }

        ContaUsuario conta = new ContaUsuario("Ana", "ana@email.com", 20);
        conta.desativar();
        System.out.println("Conta inativa pode acessar: " + conta.podeAcessar());
        conta.ativar();
        for (int i = 0; i < 3; i++) conta.registrarTentativaInvalida();
        conta.desbloquear();
        System.out.println("Depois do desbloqueio: " + conta.isBloqueada()
                + " | tentativas: " + conta.getTentativasInvalidas());
    }
}
```

## unidade-04-exercicios-exercicio03

`jailson/unidade04/exercicios/Exercicio03.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.laboratorio.ContaUsuario;

// Unidade 4, item 57, etapas 5 e 6: alterar nome e e-mail com validação.
public class Exercicio03 {
    public static void main(String[] args) {
        ContaUsuario conta = new ContaUsuario("Ana", "ana@email.com", 20);
        conta.alterarEmail(null);
        conta.alterarEmail("sem-arroba");
        System.out.println("Após e-mails inválidos: " + conta.getEmail());

        conta.alterarEmail("  ana.nova@exemplo.com  ");
        System.out.println("E-mail válido: " + conta.getEmail());

        conta.alterarNome("   ");
        System.out.println("Após nome vazio: " + conta.getNome());
        conta.alterarNome("  Ana Maria  ");
        System.out.println("Nome sem espaços externos: " + conta.getNome());
    }
}
```

## unidade-04-exercicios-exercicio04

`jailson/unidade04/exercicios/Exercicio04.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.laboratorio.PlanoCurso;

// Unidade 4, item 57, etapas 7 e 8: quatro planos de curso.
public class Exercicio04 {
    public static void main(String[] args) {
        PlanoCurso planoA = new PlanoCurso("Plano A", 40, true);
        PlanoCurso planoB = new PlanoCurso("Plano B", 0, true);
        PlanoCurso planoC = new PlanoCurso("Plano C", 60, false);
        PlanoCurso planoD = new PlanoCurso("Plano D", 1, true);

        System.out.println(planoA.getNome() + " pode ser ofertado: " + planoA.podeSerOfertado());
        System.out.println(planoB.getNome() + " pode ser ofertado: " + planoB.podeSerOfertado());
        System.out.println(planoC.getNome() + " pode ser ofertado: " + planoC.podeSerOfertado());
        System.out.println(planoD.getNome() + " pode ser ofertado: " + planoD.podeSerOfertado());
    }
}
```

## unidade-04-exercicios-exercicio05

`jailson/unidade04/exercicios/Exercicio05.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.laboratorio.ContaUsuario;

// Unidade 4, item 58: suspensão temporária e quatro cenários.
public class Exercicio05 {
    public static void main(String[] args) {
        ContaUsuario conta = new ContaUsuario("Ana", "ana@email.com", 20);
        conta.suspender();
        System.out.println("1 — Suspensa pode acessar: " + conta.podeAcessar());

        conta.encerrarSuspensao();
        System.out.println("2 — Suspensão encerrada: " + conta.podeAcessar());

        conta.desativar();
        conta.suspender();
        conta.encerrarSuspensao();
        System.out.println("3 — Inativa após suspensão: " + conta.podeAcessar());

        ContaUsuario bloqueada = new ContaUsuario("Bia", "bia@email.com", 20);
        for (int i = 0; i < 3; i++) bloqueada.registrarTentativaInvalida();
        bloqueada.suspender();
        bloqueada.encerrarSuspensao();
        System.out.println("4 — Bloqueada após suspensão: " + bloqueada.podeAcessar());
    }
}
```

## unidade-04-exercicios-exercicio06

`jailson/unidade04/exercicios/Exercicio06.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.desafio.Carrinho;

// Unidade 4, itens 59 e 60: desafio do carrinho, com oito cenários.
public class Exercicio06 {
    public static void main(String[] args) {
        Carrinho carrinho = new Carrinho();
        System.out.println("1 — Recém-criado pode finalizar: " + carrinho.podeFinalizarCompra());

        carrinho.adicionarItem(10);
        System.out.println("2 — Um item pode finalizar: " + carrinho.podeFinalizarCompra());

        carrinho.adicionarItem(20);
        System.out.println("3 — Vários itens: " + carrinho.getQuantidadeItens() + " | total: " + carrinho.getValorTotal());

        carrinho.desativar();
        System.out.println("4 — Inativo pode finalizar: " + carrinho.podeFinalizarCompra());

        carrinho.ativar();
        carrinho.adicionarItem(-10);
        System.out.println("5 — Após valor negativo, total: " + carrinho.getValorTotal());

        carrinho.removerItem(10);
        System.out.println("6 — Após remoção, total: " + carrinho.getValorTotal());

        Carrinho vazio = new Carrinho();
        vazio.removerItem(10);
        System.out.println("7 — Remoção de vazio, quantidade: " + vazio.getQuantidadeItens());

        Carrinho gratuito = new Carrinho();
        gratuito.adicionarItem(0);
        System.out.println("8 — Total zero pode finalizar: " + gratuito.podeFinalizarCompra());
    }
}
```

## unidade-04-exercicios-exercicio07

`jailson/unidade04/exercicios/Exercicio07.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.recuperacao.ContaBancaria;

// Unidade 4, item 73: recuperação — conta bancária simplificada.
public class Exercicio07 {
    public static void main(String[] args) {
        ContaBancaria conta = new ContaBancaria("Ana", 0);
        System.out.println("Saldo inicial: " + conta.getSaldo());

        conta.depositar(100);
        System.out.println("Após depósito válido: " + conta.getSaldo());

        conta.depositar(-10);
        System.out.println("Após depósito negativo: " + conta.getSaldo());

        conta.sacar(101);
        System.out.println("Após saque superior ao saldo: " + conta.getSaldo());

        conta.desativar();
        conta.sacar(50);
        System.out.println("Após saque em conta inativa: " + conta.getSaldo());

        conta.ativar();
        conta.sacar(100);
        System.out.println("Após saque igual ao saldo: " + conta.getSaldo());
    }
}
```

## unidade-04-exercicios-exercicio08

`jailson/unidade04/exercicios/Exercicio08.java`

```java
package jailson.unidade04.exercicios;

import jailson.unidade04.exemplos.Aluno;
import jailson.unidade04.exemplos.Notificador;
import jailson.unidade04.exemplos.NotificadorEmail;

// Unidade 4, itens 49 a 54: exemplos de herança e interface.
public class Exercicio08 {
    public static void main(String[] args) {
        Aluno aluno = new Aluno("Ana", "QA001");
        System.out.println("Nome herdado de Usuario: " + aluno.getNome());
        System.out.println("Matrícula: " + aluno.getMatricula());

        Notificador notificador = new NotificadorEmail();
        notificador.enviar("Exemplo de interface em Java");
    }
}
```

## unidade-04-exercicios-exercicio09

`jailson/unidade04/exercicios/Exercicio09.java`

```java
package jailson.unidade04.exercicios;

// Diagnóstico da disciplina; as respostas são apresentadas no console.
public class Exercicio09 {
    public static void main(String[] args) {
        System.out.println("""
## Diagnóstico — item 5
| Questão | Resposta | Justificativa |
|---|---|---|
| 1 — nome e idade | B — dois valores armazenados | Variáveis guardam dados. |
| 2 — método | A — comportamento ou operação | Métodos representam ações ou consultas. |
| 3 — centenas de variáveis para clientes | C — dificuldade de organização e manutenção | Objetos agrupam dados e operações relacionados. |
| 4 — comportamento | C — bloquearConta() | É uma operação, enquanto nome e idade são dados. |
| 5 — dado de usuário | C — idade | É um atributo do estado do usuário. |

""");
    }
}
```

## unidade-04-exercicios-exercicio10

`jailson/unidade04/exercicios/Exercicio10.java`

```java
package jailson.unidade04.exercicios;

// Teste de aprendizagem da disciplina; as respostas são apresentadas no console.
public class Exercicio10 {
    public static void main(String[] args) {
        System.out.println("""
## Teste de aprendizagem — item 70
| Questão | Resposta | Justificativa |
|---|---|---|
| 1 — classe e objeto | B — estrutura e instância | A classe define; o objeto concretiza uma instância com estado próprio. |
| 2 — private int tentativas | C — atributo | Guarda estado da instância. |
| 3 — criar objeto | C — Usuario usuario = new Usuario(); | new chama a criação e inicialização da instância. |
| 4 — construtor | B — inicializar novo objeto | Define o estado inicial a partir dos parâmetros. |
| 5 — private | C — acesso direto restrito à própria classe | No contexto introdutório da unidade, impede alteração direta por outra classe. |
| 6 — this.email = email | A — atributo recebe parâmetro | this identifica o objeto atual. |
| 7 — limite de três tentativas | C — 2, 3 e 4 | Valores ao redor da transição ajudam a detectar comparação incorreta. |
| 8 — interface | B — contrato de comportamento implementado | Uma implementação fornece as operações do contrato. |
| 9 — chamada em referência null | B — sem objeto e possível erro em execução | A chamada mostrada provoca NullPointerException. |
| 10 — testabilidade | B — observar, controlar e verificar comportamento | Estado observável e operações claras ajudam os testes. |

""");
    }
}
```

## unidade-04-exercicios-exercicio11

`jailson/unidade04/exercicios/Exercicio11.java`

```java
package jailson.unidade04.exercicios;

// Questões de orientação a objetos.
public class Exercicio11 {
    public static void main(String[] args) {
        System.out.println("""
## Parte E do entregável — conceitos
| Conceito | Explicação com o código entregue |
|---|---|
| Classe | Molde que define dados e comportamentos; por exemplo ContaUsuario. |
| Objeto | Instância criada por new ContaUsuario(...), com seus próprios dados. |
| Atributo | Dado de estado, como ativa, suspensa ou tentativasInvalidas. |
| Método | Operação ou consulta, como suspender() ou podeAcessar(). |
| Construtor | Inicializa o objeto; ContaUsuario(String, String, int) configura a conta ativa, desbloqueada, não suspensa e com zero tentativas. |
| Interface | Contrato como Notificador, cuja operação enviar é implementada por NotificadorEmail. A demonstração escreve no console. |
| Herança | Aluno extends Usuario reutiliza o nome da classe base; super(nome) chama seu construtor. |
| Encapsulamento | Campos privados são alterados por operações controladas, preservando regras. |
| null | Referência sem objeto; não equivale a uma conta desativada, vazia ou com zero tentativas. |
| Estado e comportamento | A tentativa inválida muda o contador e pode mudar bloqueio; podeAcessar consulta o estado sem modificá-lo. |

## Item 47 e laboratório — por que esses limites?
Nas tentativas, 2 ainda não bloqueia, 3 inicia o bloqueio e 4 deve continuar bloqueado. Nas idades, 17 não pode acessar, enquanto 18 e 19 podem quando as demais condições são satisfeitas. Esses conjuntos investigam a fronteira da mudança de comportamento.

## Item 48 — investigação do construtor
A classe base do material permite nome e e-mail vazios ou null e idade negativa. A evolução solicitada trata alterações de nome e e-mail, sem definir todas as regras de construção. Essa limitação foi preservada e documentada, sem inventar idade máxima na Unidade 4. Antes de uma aplicação real, o time precisaria definir invariantes de construção, política de rejeição e normalização. A regra de acesso continua impedindo menor de 18 anos.

## Parte F / item 61 — regras protegidas e responsabilidades de quem usa
**ContaUsuario:** protege campos privados; não libera acesso para menor, inativa, bloqueada ou suspensa; bloqueia no terceiro erro; preserva nome/e-mail ao receber alterações inválidas. Encerrar suspensão não ativa nem desbloqueia a conta. A validação de e-mail procura apenas @ e não comprova formato completo ou propriedade do endereço.

**Carrinho:** protege quantidade e total não negativos; rejeita preços negativos e não finitos; só remove uma ocorrência de item existente; permite finalizar somente ativo, não vazio e com total positivo. Guarda valores dos itens para impedir remoções fictícias e calcula valores decimais com BigDecimal. Não cria produtos, estoque, impostos nem integração de pagamento.

**Ainda depende do chamador:** autenticar e autorizar quem chama ativar, desbloquear e encerrarSuspensao; fornecer identidade e dados de construção corretos; encaminhar preços confiáveis e executar a confirmação real da compra. O exemplo local não implementa permissões, persistência, rede nem concorrência. O chamador precisa consultar podeAcessar antes de representar um acesso concedido.

## Recuperação — operações que alteram estado
depositar altera saldo quando recebe valor positivo e finito; sacar altera saldo quando a conta está ativa e o valor positivo não supera o saldo. ativar e desativar mudam a situação. podeSacar é apenas consulta. Depósitos na conta inativa foram mantidos permitidos porque o enunciado restringe explicitamente o saque; essa decisão está documentada, sem ampliar a restrição por suposição.

""");
    }
}
```

## unidade-04-exercicios-exercicio12

`jailson/unidade04/exercicios/Exercicio12.java`

```java
package jailson.unidade04.exercicios;

// Autoavaliação da Unidade 4.
public class Exercicio12 {
    public static void main(String[] args) {
        System.out.println("""
# U04 — Autoavaliação e conferência dos entregáveis

## Escala pessoal
1 — Ainda não consigo · 2 — Consigo com ajuda · 3 — Consigo sozinho · 4 — Consigo explicar para outra pessoa.

A marcação é pessoal: execute, altere um exemplo e explique o resultado antes de escolher o nível. As evidências abaixo apoiam essa decisão e não presumem a sua experiência.

| Competência | Evidência para estudar e demonstrar | Seu nível |
|---|---|---|
| Diferenciar classe e objeto | 04_Questoes_Resolvidas.md | A marcar: 1 / 2 / 3 / 4 |
| Criar objeto | ProgramaConta.java | A marcar: 1 / 2 / 3 / 4 |
| Identificar atributos e métodos | ContaUsuario.java | A marcar: 1 / 2 / 3 / 4 |
| Entender estado e comportamento | Matriz das tentativas | A marcar: 1 / 2 / 3 / 4 |
| Criar construtor | PlanoCurso.java | A marcar: 1 / 2 / 3 / 4 |
| Explicar this | ContaUsuario.java e conceitos | A marcar: 1 / 2 / 3 / 4 |
| Entender encapsulamento | Carrinho.java | A marcar: 1 / 2 / 3 / 4 |
| Utilizar private | AcessoPrivado e seu diagnóstico | A marcar: 1 / 2 / 3 / 4 |
| Reconhecer herança | Aluno extends Usuario | A marcar: 1 / 2 / 3 / 4 |
| Entender interface | Notificador e NotificadorEmail | A marcar: 1 / 2 / 3 / 4 |
| Criar objetos por cenário | TestesUnidade04.java | A marcar: 1 / 2 / 3 / 4 |
| Explicar null | ObjetoNulo e diagnóstico de execução | A marcar: 1 / 2 / 3 / 4 |

## Reflexão de apoio
- Explique com suas palavras uma regra e seu limite.
- Mostre uma evidência que confirma um cenário e diga o que ela não comprova.
- Identifique uma dúvida que precisaria ser resolvida com o time.
- Escolha um cenário, altere um dado e antecipe o resultado antes de executar.

## Conferência da entrega
As resoluções e as evidências estão relacionadas em MAPA_EXERCICIOS.md, na raiz do projeto. Confira o checklist do laboratório e, nas unidades com Java, compare matriz e saída do console. A rubrica do professor é a referência para atribuição de nota; este material não atribui nota oficial ou nível pessoal ao aluno.

""");
    }
}
```

## unidade-04-exercicios-exercicio13

`jailson/unidade04/exercicios/Exercicio13.java`

```java
package jailson.unidade04.exercicios;

// Exercício de depuração.
public class Exercicio13 {
    public static void main(String[] args) {
        System.out.println("""
# U04 — Erros provocados e mensagens observadas

Execução real: 2026-10-30T18:34:19-03:00. As falhas abaixo são intencionais e isoladas.
Os arquivos .java.txt não fazem parte das raízes de código do IntelliJ.

## AcessoPrivado

Compilador — exit code: 1

```text
C:\\Users\\Elton Silva\\Documents\\Codex\\2026-10-30\\acs\\outputs\\Java_Quality_Assurance\\build\\depuracao\\AcessoPrivado\\AcessoPrivado.java:6: error: bloqueada has private access in ContaUsuario
        conta.bloqueada = true;
             ^
1 error
```

## ConstrutorIncorreto

Compilador — exit code: 1

```text
C:\\Users\\Elton Silva\\Documents\\Codex\\2026-10-30\\acs\\outputs\\Java_Quality_Assurance\\build\\depuracao\\ConstrutorIncorreto\\ConstrutorIncorreto.java:5: error: constructor ContaUsuario in class ContaUsuario cannot be applied to given types;
        ContaUsuario conta = new ContaUsuario("Ana");
                             ^
  required: String,String,int
  found:    String
  reason: actual and formal argument lists differ in length
1 error
```

## ObjetoNulo

Compilador — exit code: 0

```text
(sem mensagens)
```

Execução — exit code: 1

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "unidade04.laboratorio.ContaUsuario.podeAcessar()" because "<local1>" is null
	at ObjetoNulo.main(ObjetoNulo.java:6)
```

## Correções e interpretação

- AcessoPrivado: bloqueada é private. Usar as operações públicas apropriadas; não tornar o campo público.
- ConstrutorIncorreto: fornecer nome, e-mail e idade para a assinatura existente.
- ObjetoNulo: a referência não aponta para uma ContaUsuario. Criar uma instância antes da chamada ou tratar ausência explicitamente.
- Compilação verifica estrutura e tipos; a chamada em null é erro de execução; uma comparação de limite errada é erro lógico.

""");
    }
}
```

## unidade-04-exercicios-exercicio14

`jailson/unidade04/exercicios/Exercicio14.java`

```java
package jailson.unidade04.exercicios;

// Matriz do laboratório.
public class Exercicio14 {
    public static void main(String[] args) {
        System.out.println("""
# U04 — Matriz de resultados reais

Execução: 2026-10-30T18:34:19-03:00 (UTC−03:00). 77 verificações; 77 aprovadas.

Cada linha compara o valor esperado definido no cenário com o valor produzido pelo programa.
Na Unidade 4, uma sequência pode verificar várias propriedades do mesmo cenário.

| Caso / propriedade | Esperado | Obtido | Status |
|---|---|---|---|
| U04-CONTA-01-inicial-ativa | true | true | APROVADO |
| U04-CONTA-02-inicial-desbloqueada | false | false | APROVADO |
| U04-CONTA-03-inicial-zero-tentativas | 0 | 0 | APROVADO |
| U04-CONTA-04-adulto-ativo-acessa | true | true | APROVADO |
| U04-LIMITE-0-bloqueio | false | false | APROVADO |
| U04-LIMITE-0-contador | 0 | 0 | APROVADO |
| U04-LIMITE-1-bloqueio | false | false | APROVADO |
| U04-LIMITE-1-contador | 1 | 1 | APROVADO |
| U04-LIMITE-2-bloqueio | false | false | APROVADO |
| U04-LIMITE-2-contador | 2 | 2 | APROVADO |
| U04-LIMITE-3-bloqueio | true | true | APROVADO |
| U04-LIMITE-3-contador | 3 | 3 | APROVADO |
| U04-LIMITE-4-bloqueio | true | true | APROVADO |
| U04-LIMITE-4-contador | 4 | 4 | APROVADO |
| U04-IDADE-17 | false | false | APROVADO |
| U04-IDADE-18 | true | true | APROVADO |
| U04-IDADE-19 | true | true | APROVADO |
| U04-CONTA-05-inativa | false | false | APROVADO |
| U04-CONTA-06-reativada | true | true | APROVADO |
| U04-CONTA-07-sucesso-zera-contador | 0 | 0 | APROVADO |
| U04-CONTA-08-desbloqueio | false | false | APROVADO |
| U04-CONTA-09-desbloqueio-zera | 0 | 0 | APROVADO |
| U04-SUSP-01-adulto-suspenso | false | false | APROVADO |
| U04-SUSP-02-retomada | true | true | APROVADO |
| U04-SUSP-03-retomada-nao-ativa-conta | false | false | APROVADO |
| U04-SUSP-04-retomada-nao-desbloqueia | false | false | APROVADO |
| U04-CONTA-10-sucesso-invalido-nao-zera | 3 | 3 | APROVADO |
| U04-SUSP-05-desbloqueio-nao-encerra-suspensao | false | false | APROVADO |
| U04-EMAIL-01-null-preserva | ana@email.com | ana@email.com | APROVADO |
| U04-EMAIL-02-vazio-preserva | ana@email.com | ana@email.com | APROVADO |
| U04-EMAIL-03-sem-arroba-preserva | ana@email.com | ana@email.com | APROVADO |
| U04-EMAIL-04-valido | novo@exemplo.com | novo@exemplo.com | APROVADO |
| U04-NOME-01-invalidos-preservam | Ana | Ana | APROVADO |
| U04-NOME-02-remove-espacos | Ana Maria | Ana Maria | APROVADO |
| U04-CONTA-11-objetos-independentes | Ana | Ana | APROVADO |
| U04-PLANO-1 | true | true | APROVADO |
| U04-PLANO-2 | false | false | APROVADO |
| U04-PLANO-3 | false | false | APROVADO |
| U04-PLANO-4 | true | true | APROVADO |
| U04-PLANO-5-desativado | false | false | APROVADO |
| U04-PLANO-6-reativado | true | true | APROVADO |
| U04-PLANO-7-negativo | false | false | APROVADO |
| U04-CARR-01-inicial-zero-itens | 0 | 0 | APROVADO |
| U04-CARR-02-inicial-total0 | 0.0 | 0.0 | APROVADO |
| U04-CARR-03-inicial-ativo | true | true | APROVADO |
| U04-CARR-04-vazio-nao-finaliza | false | false | APROVADO |
| U04-CARR-05-um-item | true | true | APROVADO |
| U04-CARR-06-varios-itens | 2 | 2 | APROVADO |
| U04-CARR-07-soma | 30.0 | 30.0 | APROVADO |
| U04-CARR-08-inativo | false | false | APROVADO |
| U04-CARR-09-negativo-preserva-total | 30.0 | 30.0 | APROVADO |
| U04-CARR-10-negativo-preserva-quantidade | 2 | 2 | APROVADO |
| U04-CARR-11-remocao-total | 20.0 | 20.0 | APROVADO |
| U04-CARR-12-remocao-itens | 1 | 1 | APROVADO |
| U04-CARR-13-inexistente-preserva | 20.0 | 20.0 | APROVADO |
| U04-CARR-14-remover-vazio | 0 | 0 | APROVADO |
| U04-CARR-15-esvaziado-total-zero | 0.0 | 0.0 | APROVADO |
| U04-CARR-16-item-gratis-total-zero | false | false | APROVADO |
| U04-CARR-17-nao-finitos-preservam | 1 | 1 | APROVADO |
| U04-CARR-18-decimais | 0.3 | 0.3 | APROVADO |
| U04-CARR-19-sem-residuo | 0.0 | 0.0 | APROVADO |
| U04-CARR-20-remove-uma-ocorrencia | 1 | 1 | APROVADO |
| U04-BANCO-01-zero | 0.0 | 0.0 | APROVADO |
| U04-BANCO-02-inicial-ativa | true | true | APROVADO |
| U04-BANCO-03-deposito-valido | 100.0 | 100.0 | APROVADO |
| U04-BANCO-04-deposito-negativo | 100.0 | 100.0 | APROVADO |
| U04-BANCO-05-saque-superior | 100.0 | 100.0 | APROVADO |
| U04-BANCO-06-inativa-preserva-saldo | 100.0 | 100.0 | APROVADO |
| U04-BANCO-07-inativa-pode-sacar | false | false | APROVADO |
| U04-BANCO-08-saque-igual-saldo | 0.0 | 0.0 | APROVADO |
| U04-BANCO-09-saque-zero | false | false | APROVADO |
| U04-BANCO-10-saque-negativo | 0.0 | 0.0 | APROVADO |
| U04-BANCO-11-deposito-nan | 0.0 | 0.0 | APROVADO |
| U04-BANCO-12-saldo-inicial-negativo | IllegalArgumentException | IllegalArgumentException | APROVADO |
| U04-BANCO-13-saldo-infinito | IllegalArgumentException | IllegalArgumentException | APROVADO |
| U04-EXEMPLO-heranca-super | Ana | Ana | APROVADO |
| U04-EXEMPLO-matricula | QA001 | QA001 | APROVADO |

""");
    }
}
```

## unidade-04-laboratorio-contausuario

`jailson/unidade04/laboratorio/ContaUsuario.java`

```java
package jailson.unidade04.laboratorio;

/** U04, itens 33–58: classe evoluída, com e-mail, nome e suspensão temporária. */
public class ContaUsuario {
    private String nome;
    private String email;
    private final int idade;
    private boolean ativa;
    private boolean bloqueada;
    private int tentativasInvalidas;
    private boolean suspensa;

    public ContaUsuario(String nome, String email, int idade) {
        // O enunciado pede investigar o construtor, sem impor novas regras a ele.
        this.nome = nome;
        this.email = email;
        this.idade = idade;
        this.ativa = true;
        this.bloqueada = false;
        this.tentativasInvalidas = 0;
        this.suspensa = false;
    }

    public String getNome() { return nome; }
    public String getEmail() { return email; }
    public int getIdade() { return idade; }
    public boolean isAtiva() { return ativa; }
    public boolean isBloqueada() { return bloqueada; }
    public boolean isSuspensa() { return suspensa; }
    public int getTentativasInvalidas() { return tentativasInvalidas; }

    public boolean podeAcessar() {
        return idade >= 18 && ativa && !bloqueada && !suspensa;
    }

    public void registrarTentativaInvalida() {
        // Evita overflow do contador; a conta continua bloqueada após o limite.
        if (tentativasInvalidas < Integer.MAX_VALUE) {
            tentativasInvalidas++;
        }
        if (tentativasInvalidas >= 3) {
            bloqueada = true;
        }
    }

    public void registrarLoginComSucesso() {
        // Um sucesso só é válido em uma conta que tem acesso liberado.
        if (podeAcessar()) {
            tentativasInvalidas = 0;
        }
    }

    public void desativar() { ativa = false; }
    public void ativar() { ativa = true; }
    public void suspender() { suspensa = true; }
    public void encerrarSuspensao() { suspensa = false; }

    public void desbloquear() {
        bloqueada = false;
        tentativasInvalidas = 0;
    }

    public void alterarEmail(String novoEmail) {
        if (novoEmail == null || novoEmail.trim().isEmpty() || !novoEmail.contains("@")) {
            return;
        }
        email = novoEmail.trim();
    }

    public void alterarNome(String novoNome) {
        if (novoNome == null || novoNome.trim().isEmpty()) {
            return;
        }
        nome = novoNome.trim();
    }
}
```

## unidade-04-laboratorio-planocurso

`jailson/unidade04/laboratorio/PlanoCurso.java`

```java
package jailson.unidade04.laboratorio;

public class PlanoCurso {
    private final String nome;
    private final int cargaHoraria;
    private boolean ativo;

    public PlanoCurso(String nome, int cargaHoraria, boolean ativo) {
        this.nome = nome;
        this.cargaHoraria = cargaHoraria;
        this.ativo = ativo;
    }

    public String getNome() { return nome; }
    public int getCargaHoraria() { return cargaHoraria; }
    public boolean isAtivo() { return ativo; }
    public void ativar() { ativo = true; }
    public void desativar() { ativo = false; }

    public boolean podeSerOfertado() {
        return ativo && cargaHoraria > 0;
    }

    public static void main(String[] args) {
        PlanoCurso[] planos = {
                new PlanoCurso("Plano A", 40, true),
                new PlanoCurso("Plano B", 0, true),
                new PlanoCurso("Plano C", 60, false),
                new PlanoCurso("Plano D", 1, true)
        };
        for (PlanoCurso plano : planos) {
            System.out.println(plano.getNome() + " -> " + plano.podeSerOfertado());
        }
    }
}
```

## unidade-04-laboratorio-programaconta

`jailson/unidade04/laboratorio/ProgramaConta.java`

```java
package jailson.unidade04.laboratorio;

public class ProgramaConta {
    public static void main(String[] args) {
        ContaUsuario conta = new ContaUsuario("Ana", "ana@email.com", 20);
        System.out.println("Usuário: " + conta.getNome());
        System.out.println("Pode acessar: " + conta.podeAcessar());
        conta.registrarTentativaInvalida();
        conta.registrarTentativaInvalida();
        conta.registrarTentativaInvalida();
        System.out.println("Tentativas: " + conta.getTentativasInvalidas());
        System.out.println("Bloqueada: " + conta.isBloqueada());
        System.out.println("Pode acessar: " + conta.podeAcessar());
        conta.desbloquear();
        conta.suspender();
        System.out.println("Suspensa: " + conta.isSuspensa() + " | Pode acessar: " + conta.podeAcessar());
        conta.encerrarSuspensao();
        System.out.println("Após encerrar suspensão: " + conta.podeAcessar());
    }
}
```

## unidade-04-recuperacao-contabancaria

`jailson/unidade04/recuperacao/ContaBancaria.java`

```java
package jailson.unidade04.recuperacao;

import java.math.BigDecimal;

/** Simulação local didática, sem conexão com qualquer banco ou serviço financeiro. */
public class ContaBancaria {
    private final String titular;
    private BigDecimal saldo;
    private boolean ativa = true;

    public ContaBancaria(String titular, double saldoInicial) {
        if (!Double.isFinite(saldoInicial) || saldoInicial < 0) {
            throw new IllegalArgumentException("Saldo inicial deve ser finito e não negativo");
        }
        this.titular = titular;
        this.saldo = BigDecimal.valueOf(saldoInicial);
    }

    public String getTitular() { return titular; }
    public double getSaldo() { return saldo.doubleValue(); }
    public boolean isAtiva() { return ativa; }
    public void ativar() { ativa = true; }
    public void desativar() { ativa = false; }

    public void depositar(double valor) {
        if (!Double.isFinite(valor) || valor <= 0) return;
        BigDecimal novoSaldo = saldo.add(BigDecimal.valueOf(valor));
        if (Double.isFinite(novoSaldo.doubleValue())) {
            saldo = novoSaldo;
        }
    }

    public boolean podeSacar(double valor) {
        return ativa && Double.isFinite(valor) && valor > 0
                && BigDecimal.valueOf(valor).compareTo(saldo) <= 0;
    }

    public void sacar(double valor) {
        if (podeSacar(valor)) {
            saldo = saldo.subtract(BigDecimal.valueOf(valor));
        }
    }

    public static void main(String[] args) {
        ContaBancaria conta = new ContaBancaria("Ana", 0);
        conta.depositar(50);
        conta.sacar(50);
        System.out.println("Saldo após depósito e saque: " + conta.getSaldo());
    }
}
```
