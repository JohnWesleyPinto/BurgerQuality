# BurgerQuality 🍔

**BurgerQuality** é um protótipo de software integrado para controle de estoque, caixa, comanda por mesas e precificação inteligente para hamburguerias, desenvolvido como trabalho acadêmico de **Gestão da Qualidade de Software** baseado na norma **ISO/IEC 25010** (Modelo de Qualidade de Produto de Software).

**Desenvolvido por:** Jamilly Santos de Lima, Maria Rafaela Nunes da Silva e John Wesley

A aplicação foi desenvolvida seguindo os princípios de *Single Page Application* (SPA) estática utilizando tecnologias web puras (HTML5, CSS3, ES6) e persistência de dados no `localStorage` do navegador para simular um banco de dados real.

---

## 🚀 Funcionalidades Principais

O sistema é dividido em perfis operacionais de salão e gerenciais com controle de privilégios:

1. **📊 Dashboard (Gerente):** 
   - Visão consolidada de KPIs financeiros: **Faturamento Total**, **Valor Monetário do Estoque** e **Insumos Críticos** (abaixo do estoque mínimo).
   - Gráfico de barras responsivo (HTML/CSS) com faturamento histórico segmentado por categoria (*Hambúrguer*, *Bebida*, *Batata*, *Molho da Casa*), filtrável por **Dia**, **Semana** ou **Mês**.
2. **🧪 Produção Interna de Molhos (Gerente):**
   - Lógica de fabricação de 3 molhos artesanais: *Maionese Verde*, *Molho Especial* e *Molho Barbecue*.
   - A produção consome insumos primários (óleo, ovos, alho, picles) e abastece o estoque de molhos artesanais (g).
3. **📖 Cardápio (Gerente):**
   - Cadastro categorizado de hambúrgueres (com blends de pesos variados), bebidas latas, batatas fritas e molhos extras.
   - Fichas técnicas com cálculo de CMV e preço de venda sugerido pela fórmula de negócios: $Preço = CMV / 0.30$.
4. **💁‍♂️ Garçom (Mesa):**
   - Mapa do salão com 8 mesas interativas controladas por cores de status: Verde (Livre), Amarelo (Ocupada - consumo ativo) e Vermelho Pulsante (Mesa solicitou a conta).
   - Painel de comanda reativo para lançamento rápido de itens e envio das comandas de comida diretamente para o chapeiro.
5. **🛒 Caixa (Pagamento):**
   - Seleção simplificada de mesas em cobrança e extrato detalhado de consumo.
   - Validação transacional de estoque: impede o recebimento e alerta em vermelho se algum insumo da comanda estiver esgotado no estoque físico.
   - Baixa consolidada automática dos insumos primários da comanda no estoque após o fechamento da conta.
6. **🍳 Chapeiro (Cozinha):**
   - Fila de comandas de preparação em tempo real com receitas explodidas.
   - Timers de controle de prioridade por cor baseados no tempo de espera do cliente.
7. **🧪 Autotestes (QA):**
   - Suíte integrada de testes automatizados que valida programaticamente as características de **Segurança (RBAC)**, **Confiabilidade (Estoque Zerado)** e **Adequação Funcional (Cálculo CMV)**.

---

## 🔑 Perfis de Acesso e PINs Padrão (RBAC)

O terminal possui controle de acesso reativo por papel. Ao abrir o sistema, faça login usando as credenciais abaixo:

* **Carlos Gerente (Gerente Geral):** PIN `123` (Acesso irrestrito a todas as 6 abas).
* **Marcos Garçom (Atendimento):** PIN `111` (Acesso apenas à aba de Garçom).
* **Aline Operadora (Caixa):** PIN `222` (Acesso apenas à aba de Caixa).
* **João Chapeiro (Cozinha):** PIN `333` (Acesso apenas à aba de Chapeiro/Cozinha).

> [!TIP]
> O Gerente pode cadastrar novos usuários e configurar suas permissões de tela individualmente na seção de **Usuários e Acesso** no rodapé do painel de controle.

---

## 📂 Estrutura do Projeto

O projeto é mantido em uma estrutura simples e desacoplada:

```
Quali_Software/
├── index.html            # Estrutura HTML5 semântica e Login Overlay
├── style.css             # Estilização premium, glassmorphism e animações
├── app.js                # Lógica de negócio, controle de mesas, sessões e testes QA
├── relatorio_tecnico.md  # Relatório Técnico acadêmico sob os critérios da ISO/IEC 25010
└── README.md             # Documentação de entrada do projeto
```

---

## 🛠️ Como Rodar a Aplicação

Por se tratar de um software estático de frontend, não há necessidade de compilação ou instalação de dependências pesadas.

### Método 1: Servidor HTTP Local (Recomendado)
Para evitar bloqueios de CORS locais em navegadores rígidos ao ler arquivos locais, inicialize um servidor web simples.

**Usando Python:**
No diretório do projeto, execute:
```bash
python3 -m http.server 8000
```
Acesse no navegador: **`http://localhost:8000`**

**Usando Node.js (npx):**
```bash
npx serve .
```

### Método 2: Execução Direta
Dê duplo clique no arquivo [index.html](file:///home/john/Desktop/ESTUDO_PESSOAL/Quali_Software/index.html) para abri-lo diretamente no seu navegador.

---

## 📊 Relatório Técnico ISO/IEC 25010

O relatório técnico completo detalhando a garantia de qualidade de software pode ser acessado em [relatorio_tecnico.md](file:///home/john/Desktop/ESTUDO_PESSOAL/Quali_Software/relatorio_tecnico.md). Ele abrange:
- **Seção A:** Planejamento e indicadores de qualidade.
- **Seção B:** Avaliação de Adequação Funcional, Usabilidade, Confiabilidade, Segurança e Manutenibilidade, apontando limitações e prints.
- **Seção C:** Resultados do roteiro de testes executado.
- **Seção D:** Fórmulas matemáticas de QA para taxa de testes aprovados, latência e Clean Code.
- **Seção E:** Parecer técnico final de aprovação com restrições de segurança física local.
