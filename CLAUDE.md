# Parabolis

SaaS de ERP + CRM para revendas de veículos (foco em seminovos), vendido para várias lojas (multi-tenant). Cliente piloto: Elite Automóveis (Londrina/PR), revenda real que vai usar o sistema em produção e validar as funcionalidades.

Principal concorrente: Revenda Mais (revendamais.com.br).

## Stack
- PHP + Laravel
- Inertia.js + Vue
- Multi-tenancy desde o início: todo dado de negócio pertence a um tenant (revenda) e, quando fizer sentido, a uma loja dentro dele. Nunca vazar dados entre tenants.

## Módulos

### Base SaaS
Tenants, lojas, usuários, papéis/permissões, onboarding da revenda, planos e assinatura.

### ERP (operacional)
- **Estoque de veículos**: cada carro é único. Placa, chassi, Renavam, marca/modelo/versão, ano fab./modelo, km, opcionais, fotos e status (em preparação, disponível, reservado, vendido).
- **Custo e margem por veículo**: preço de compra + gastos de preparação (funilaria, mecânica, higienização, documentação). Mostrar margem real e tempo em pátio, com alerta de carro parado.
- **Avaliação de troca**: usado que entra na negociação, valor de avaliação, consulta FIPE. Ao fechar a venda, o carro da troca entra automaticamente no estoque com o custo correto.
- **Vendas e contratos**: proposta, venda combinando entrada, financiamento e troca; contrato de compra e venda e recibo em PDF.
- **Comissões** de vendedores.
- **Financeiro**: contas a pagar/receber, fluxo de caixa, conciliação.
- **Documentação/despachante**: transferência, débitos, multas, laudo cautelar.
- **Fiscal**: NF-e de entrada e saída via API terceira (Focus NFe, NFE.io ou PlugNotas), não implementar do zero.
- **Relatórios**: DRE, faturamento, despesas, comissões, giro de estoque.

### CRM (comercial)
- Leads centralizados (site, WhatsApp, portais, Instagram, visita à loja), com origem registrada.
- Funil em kanban: novo, atendimento, test drive, proposta, financiamento em análise, fechado, perdido (com motivo).
- Agenda, tarefas, follow-up e alerta de lead parado.
- Histórico do cliente: carros vistos, propostas, compras, veículo de troca.
- Pós-venda: aniversário de compra, oferta de recompra/troca.

### Integrações (fases posteriores)
Tabela FIPE, site público da loja gerado a partir do estoque, WhatsApp Cloud API oficial, portais (Webmotors, OLX, iCarros, Mercado Livre etc.), assinatura eletrônica, RENAVE, exportação contábil, IA de atendimento.

## Diferenciais buscados
- CRM e WhatsApp inclusos no plano (não como adicional pago).
- Margem real por veículo como informação central para o dono da loja.
- Fluxo de venda com troca bem resolvido.
- Interface moderna e rápida (SPA com Inertia + Vue).
- Pós-venda e recompra.

## Ordem de construção
1. Base SaaS (tenants, usuários, papéis, assinatura)
2. Estoque (veículos, fotos, custos, status, margem, tempo em estoque)
3. CRM (pessoas, leads, funil kanban, atividades, agenda)
4. Vendas (proposta, troca/financiamento, contrato PDF, comissões)
5. Financeiro
6. Integrações (FIPE, site, NF-e, WhatsApp, portais)

## Identidade
Nome: Parabolis (só a primeira letra maiúscula). Marca com paleta azul e fontes grossas.

## Convenções
- Interface e textos do sistema em português do Brasil.
- Textos de interface (botões, rótulos, mensagens, avisos, instruções) devem ser simples, diretos e fáceis de entender, sem excesso de informação ou poluição. Frases curtas, uma ideia por vez, sem jargão técnico.
- Não usar travessão (—) em textos gerados.
