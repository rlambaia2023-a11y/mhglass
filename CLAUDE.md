# mhglass — instruções para o Claude Code

Sistema personalizado para o óculos Harlafou (HeyCyan), em pt-BR, feito para ser usado sem olhar para a tela. Pastas: `app/` e `docs/`; ver também COMANDO-TIRAR.md e o app Android em `~/workspace/heycyan-app/`. Dono: Harrison Costa.

## Onde roda e estado

- PC/local; custo não registrado.

## Regras que não mudam

- **IA do produto é só Gemini** (Google), nunca OpenAI. Nunca cole chave, senha ou token no código ou no chat; credencial só nas variáveis do serviço.
- Comunicação e interface sempre em português (pt-BR).
- Nada de nova exposição pública, gasto ou serviço pago sem aprovação do Harrison.
- Não pare, apague nem altere serviço em produção sem aprovação dele.

## Como trabalhar gastando pouco crédito

- Uma tarefa por sessão, descrita em uma frase. Terminou, encerre a sessão; assunto novo, sessão nova.
- Antes de executar mudança grande, apresente o plano curto e espere aprovação.
- Leia só os arquivos da tarefa. Não varra o repositório inteiro para se localizar; se não souber onde algo fica, pergunte ou use busca pontual por nome.
- Não releia arquivo que já está no contexto da sessão.
- Implemente e teste na mesma tarefa, com o comando de teste/build do projeto quando houver.
- Commit pequeno e descritivo ao fim de cada tarefa aprovada, em português.
- Se algo falhar duas vezes do mesmo jeito, pare e relate o erro em vez de insistir em tentativas caras.

## Estado em 16/12/2026

- Pendência: aprovação do Harrison para o push do fix de compilação e teste no óculos real.
- Não faça push sem aprovação; resposta sempre falada em pt-BR é o objetivo do produto.
