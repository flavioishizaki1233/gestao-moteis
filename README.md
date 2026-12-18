# Gestão dos Motéis

Sistemas de gestão para Sfera, Rio, Real e Éden:

- `/escala/`: gerador de escala de trabalho (12x36, 5x2 e 6x1).
- `/enxoval/`: controle de enxoval da lavanderia central (envio, conferência cega, baixas e contagens), com PIN por local e uso diário vindo do Motel+.
- `/vales/`: controle de VT e VA por quinzena, com desconto das faltas e a planilha de pedido da Caju.
- `/notas/`: acompanhamento (somente leitura) das NFs e boletos que a tarefa automática do financeiro lança no Finanças (tabela `nf_boletos`, gravada pela tarefa às 8h52 e 16h52).
- `/checklist/`: checklist da limpeza das suítes pela gerente, com nota de 0 a 10 e ranking das camareiras por motel (tabelas `checklist_avaliacoes` e `checklist_tempos`; o tempo médio de limpeza vem do Motel+ toda segunda-feira).

- Página: https://escala.sferamoteis.com.br/ (vai mudar para gestao.sferamoteis.com.br)
- Dados: Supabase (projeto `gestao-moteis`), com login por e-mail e acesso por motel.
- A demanda de limpeza e os funcionários novos vêm do Motel+ toda segunda-feira, por uma tarefa agendada no Claude.

- Os dados dos funcionários (nome completo e CPF) ficam só no Supabase, protegidos por login. Nunca coloque CPF ou planilhas do RH neste repositório, porque ele é público.
