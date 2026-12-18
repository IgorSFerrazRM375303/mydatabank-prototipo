# Protótipo MyData-Bank: evolução das versões

V1, V2 e V3 estão em `index_v1.html`, `index_v2.html` e `index_v3.html`. A versão atual (V3) é `index.html`.

## V1 → V2
Origem das mudanças: revisão heurística de layout e navegabilidade (desktop e celular), feita pelo grupo antes dos testes com usuários.

| # | Problema na V1 | Impacto | Mudança na V2 |
|---|---|---|---|
| 1 | O botão "voltar" do navegador saía do protótipo | O participante do teste se perde | Cada tela tem endereço próprio (`#/painel`, `#/oportunidades`…), e o "voltar" funciona |
| 2 | No celular, os 5 menus quebravam em 2 linhas no topo | Navegação confusa no celular | Barra de navegação inferior com ícones (padrão de app bancário) |
| 3 | O seletor "Sou titular / Sou empresa" ficava no menu do produto | Mistura um controle da demonstração com o produto | O seletor foi para a barra de demonstração ("Visão: Titular / Empresa") |
| 4 | Sem indicação de novidades | O usuário não sabe o que fazer | Contador de oportunidades novas no menu |
| 5 | O painel não dizia qual era o próximo passo | Usuário novo fica sem rumo | Checklist "Primeiros passos" (conectar, ver o que a empresa recebe, autorizar, receber, revogar), alinhado ao roteiro de teste |
| 6 | Oportunidades disponíveis, autorizadas e bloqueadas misturadas | Difícil saber o que ainda falta decidir | Seções: "Para você decidir", "Autorizadas" e "Recusadas ou bloqueadas" |
| 7 | Um card bloqueado levava a um "Autorizar" desabilitado | Beco sem saída | O card explica o motivo do bloqueio e leva a "Ajustar preferências" |
| 8 | No celular, o botão "Autorizar" ficava no fim de um modal longo | Precisa rolar até o fim para decidir | Rodapé fixo com "Agora não / Autorizar" |
| 9 | Depois de autorizar, só aparecia um aviso de 3 s | O usuário não sabe o que acontece em seguida | Tela de confirmação "O que acontece agora", com os próximos atalhos |
| 10 | Histórico longo e repetitivo, sem filtro | Difícil auditar | Abas Ativos / Revogados / Histórico; filtros (autorizações, usos, pagamentos, revogações); rótulo por tipo de evento; textos encurtados |
| 11 | Consentimentos em tabela | Ruim no celular | Lista em cards, com "Revogar" e "Reautorizar" |
| 12 | Etapas do cadastro sem nome | O usuário não sabe onde está | Rótulos "Conta · Privacidade · Bancos" |
| 13 | "Avançar 1 mês" parecia uma função do produto | Confunde a banca | Marcado como "🧪 Controle de demonstração" |
| 14 | Sem indicação de foco para quem navega pelo teclado | Acessibilidade | Contorno de foco visível |

## V2 → V3

Origem: revisão do grupo depois da V2 (pontos levantados pelo Igor).

| # | Problema na V2 | Mudança na V3 |
|---|---|---|
| 1 | A página inicial só explicava bem o lado do titular | Landing com duas portas de entrada (Pessoa física / Empresa), diagrama "Como o valor circula" e seções "Para você", "Para empresas" (problema × solução, datasets, planos) e "Segurança" |
| 2 | A página inicial tinha um card com dados de uma usuária | Card removido. A página pública não mostra dados de nenhum titular |
| 3 | Sem tela de login | Tela "Entrar" com abas Pessoa física / Empresa, validação, "Esqueci minha senha" e credenciais de demonstração |
| 4 | Sem botão de sair | "Sair" no topo (titular e empresa) e no menu "Mais" do celular. Páginas internas exigem login |
| 5 | Sem validação de idade no cadastro | Data de nascimento obrigatória, com bloqueio para menores de 18 anos. Também valida o CPF (dígitos verificadores), o nome completo, o formato do e-mail, a força da senha e a confirmação |
| 6 | Sem consentimento LGPD | Nova etapa "Termos e LGPD": Termos de Uso e Política de Privacidade (com base legal por dado) legíveis, aceite obrigatório não pré-marcado, comunicações opcionais, aviso de que o compartilhamento é consentido à parte, por finalidade (art. 8º). Em Privacidade: datas dos aceites, baixar meus dados, falar com o DPO e excluir conta |
| 7 | Telas dos "Primeiros passos" sem voltar ao painel | Link "← Voltar ao painel" em todas as telas internas do titular. Nova tela "Contas conectadas" (conectar e desconectar) |
| 8 | Área da empresa com pouca informação | Cadastro empresarial em 3 etapas (CNPJ, e-mail corporativo, finalidades declaradas, 4 contratos: licença, DPA, não reidentificação, auditoria) e tela de análise (KYB). Portal com 7 áreas: Visão geral, Catálogo (filtro por finalidade), Detalhe do dataset (uso permitido/proibido, prova de consentimento, dicionário, amostra, versões), Dados e API (chave, exemplo de chamada, consumo), Projetos dedicados (criar com prévia do que o titular verá, revisão ética, funil de adesão), LGPD (documentos, finalidades, trilha de auditoria) e Faturas (repasse 30/70). Equipe com papéis e convites |
| 9 | As duas visões não se conectavam | Um projeto criado e aprovado pela empresa aparece como oportunidade para o titular ("Ver como titular") |
