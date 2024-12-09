<html>
<body>
<!--StartFragment--><html><head></head><body><p>Abaixo está um exemplo de estrutura para a <strong>Wiki</strong> do seu projeto.</p>
<p>Você pode implementar essa Wiki diretamente no GitHub ou em outra ferramenta que suporte documentação, como Notion, Confluence ou GitBook.</p>
<hr>
<h1><strong>Museu Ohary - Wiki</strong></h1>
<p>Bem-vindo à Wiki do projeto <strong>Museu Ohary</strong>. Aqui você encontrará informações detalhadas sobre a arquitetura, componentes, desenvolvimento e contribuições para o projeto.</p>
<hr>
<h2><strong>Índice</strong></h2>
<ol>
<li><a href="https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#vis%C3%A3o-geral">Visão Geral</a></li>
<li><a href="https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#arquitetura">Arquitetura</a></li>
<li><a href="https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#rotas-e-navega%C3%A7%C3%A3o">Rotas e Navegação</a></li>
<li><a href="https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#componentes">Componentes</a></li>
<li><a href="https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#estiliza%C3%A7%C3%A3o">Estilização</a></li>
<li><a href="https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#como-contribuir">Como Contribuir</a></li>
<li><a href="https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#faq">FAQ</a></li>
</ol>
<hr>
<h2><strong>Visão Geral</strong></h2>
<p><strong>Museu Ohary</strong> é uma aplicação SPA (Single Page Application) para explorar obras de arte em 3D. O projeto foi criado com o objetivo de fornecer uma experiência interativa e fluida, onde os visitantes podem navegar entre páginas sem recarregar o navegador.</p>
<hr>
<h2><strong>Arquitetura</strong></h2>
<h3>Estrutura de Diretórios</h3>
<pre><code class="language-plaintext">museu-ohary/
├── index.html            # Entrada principal da aplicação
├── js/
│   ├── config.js         # Configurações globais
│   ├── gerenciadorRoute.js # Gerenciador de rotas SPA
│   ├── MenuComponent.js  # Componente principal do menu
│   ├── MenuItemComponent.js # Itens individuais do menu
│   ├── home.js           # Página inicial
│   ├── AboutPage.js      # Página "Sobre"
│   ├── ContactPage.js    # Página "Contato"
│   ├── Exposicao.js      # Página de Exposição
│   ├── footer.js         # Componente do rodapé
├── css/
│   ├── styles.css        # Estilos globais
└── README.md             # Documentação do projeto
</code></pre>
<hr>
<h2><strong>Rotas e Navegação</strong></h2>
<h3>Roteador</h3>
<p>O roteador é responsável por controlar a navegação sem recarregar a página.</p>
<ul>
<li>Arquivo: <code inline="">gerenciadorRoute.js</code></li>
<li>Eventos usados:
<ul>
<li><code inline="">popstate</code>: Detecta mudanças na URL.</li>
<li><code inline="">click</code>: Intercepta cliques em links <code inline="">&lt;a&gt;</code> para navegar sem recarregar a página.</li>
</ul>
</li>
</ul>
<h3>Rotas Configuradas</h3>

Rota | Página Correspondente | Descrição
-- | -- | --
/ | HomePage | Página inicial do Museu Ohary.
/exposicao | ExposicaoPage | Lista de obras de arte em 3D.
/about | AboutPage | Informações sobre o museu.
/contact | ContactPage | Formulário de contato.


<hr>
<h2><strong>Componentes</strong></h2>
<h3><strong>MenuComponent</strong></h3>
<ul>
<li><strong>Descrição:</strong> Cria o menu de navegação principal.</li>
<li><strong>Propriedades:</strong>
<ul>
<li><code inline="">menuItems</code>: Array de itens do menu.</li>
<li><code inline="">title</code>: Título exibido no topo do menu.</li>
<li><code inline="">subtitle</code>: Subtítulo exibido abaixo do título.</li>
</ul>
</li>
<li><strong>Responsivo:</strong> Inclui um botão "☰" para dispositivos móveis.</li>
</ul>
<h3><strong>MenuItemComponent</strong></h3>
<ul>
<li><strong>Descrição:</strong> Representa um item individual no menu.</li>
<li><strong>Propriedades:</strong>
<ul>
<li><code inline="">label</code>: Texto exibido no menu.</li>
<li><code inline="">icon</code>: Ícone associado ao item.</li>
<li><code inline="">onClick</code>: Função executada ao clicar no item.</li>
</ul>
</li>
</ul>
<h3><strong>HomePage</strong></h3>
<ul>
<li><strong>Descrição:</strong> Página inicial com informações e destaque de obras.</li>
</ul>
<h3><strong>ExposicaoPage</strong></h3>
<ul>
<li><strong>Descrição:</strong> Exibe uma galeria de obras de arte em 3D.</li>
<li><strong>Recursos:</strong> Interatividade para explorar os modelos.</li>
</ul>
<h3><strong>ContactPage</strong></h3>
<ul>
<li><strong>Descrição:</strong> Formulário para os visitantes entrarem em contato.</li>
<li><strong>Validação:</strong> Valida os campos de entrada antes do envio.</li>
</ul>
<h3><strong>Footer</strong></h3>
<ul>
<li><strong>Descrição:</strong> Rodapé fixo com informações do museu.</li>
</ul>
<hr>
<h2><strong>Estilização</strong></h2>
<p>O projeto utiliza CSS puro com um foco em design responsivo e gradientes modernos.</p>
<ul>
<li><strong>Arquivo principal:</strong> <code inline="">styles.css</code></li>
<li><strong>Classes importantes:</strong>
<ul>
<li><code inline="">.menu-container</code>: Define o estilo do menu.</li>
<li><code inline="">.menu-item</code>: Estilo para os itens individuais.</li>
<li><code inline="">.menu-active</code>: Indica o item selecionado.</li>
</ul>
</li>
</ul>
<h3><strong>Exemplo de Gradiente</strong></h3>
<pre><code class="language-css">.bg-gradient-to-br {
    background: linear-gradient(to bottom right, #4CAF50, #2196F3);
}
</code></pre>
<hr>
<h2><strong>Como Contribuir</strong></h2>
<h3>Passo a Passo</h3>
<ol>
<li>
<p><strong>Fork o Repositório</strong><br>
Crie um fork do projeto clicando em "Fork" no GitHub.</p>
</li>
<li>
<p><strong>Clone o Repositório</strong><br>
Clone o repositório na sua máquina:</p>
<pre><code class="language-bash">git clone https://github.com/seu-usuario/museu-ohary.git
cd museu-ohary
</code></pre>
</li>
<li>
<p><strong>Crie um Branch</strong><br>
Crie um branch para sua contribuição:</p>
<pre><code class="language-bash">git checkout -b feature/nova-funcionalidade
</code></pre>
</li>
<li>
<p><strong>Teste Suas Alterações</strong><br>
Certifique-se de que suas alterações estão funcionando corretamente.</p>
</li>
<li>
<p><strong>Envie as Alterações</strong><br>
Submeta suas alterações para revisão:</p>
<pre><code class="language-bash">git push origin feature/nova-funcionalidade
</code></pre>
</li>
<li>
<p><strong>Abra um Pull Request</strong><br>
Abra um Pull Request no repositório principal.</p>
</li>
</ol>
<hr>
<h2><strong>FAQ</strong></h2>
<h3><strong>1. Como configurar o ambiente local?</strong></h3>
<p>Use um servidor como <code inline="">live-server</code> ou <code inline="">http-server</code> para rodar o projeto localmente.</p>
<h3><strong>2. O que acontece ao acessar uma rota inválida?</strong></h3>
<p>Ao acessar uma rota não registrada, o sistema exibirá um erro no console ou redirecionará para uma rota de fallback.</p>
<h3><strong>3. Posso adicionar novos componentes?</strong></h3>
<p>Sim, siga a estrutura modular existente ao criar novos componentes.</p>
<hr>
<p>Esta Wiki pode ser ampliada conforme necessário, adicionando seções para <strong>testes</strong>, <strong>problemas conhecidos</strong>, ou <strong>melhores práticas</strong> no desenvolvimento do projeto.</p></body></html><!--EndFragment-->
</body>
</html>Abaixo está um exemplo de estrutura para a **Wiki** do seu projeto. 

Você pode implementar essa Wiki diretamente no GitHub ou em outra ferramenta que suporte documentação, como Notion, Confluence ou GitBook.

---

# **Museu Ohary - Wiki**

Bem-vindo à Wiki do projeto **Museu Ohary**. Aqui você encontrará informações detalhadas sobre a arquitetura, componentes, desenvolvimento e contribuições para o projeto.

---

## **Índice**

1. [[Visão Geral](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#vis%C3%A3o-geral)](#visão-geral)
2. [[Arquitetura](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#arquitetura)](#arquitetura)
3. [[Rotas e Navegação](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#rotas-e-navega%C3%A7%C3%A3o)](#rotas-e-navegação)
4. [[Componentes](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#componentes)](#componentes)
5. [[Estilização](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#estiliza%C3%A7%C3%A3o)](#estilização)
6. [[Como Contribuir](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#como-contribuir)](#como-contribuir)
7. [[FAQ](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#faq)](#faq)

---

## **Visão Geral**

**Museu Ohary** é uma aplicação SPA (Single Page Application) para explorar obras de arte em 3D. O projeto foi criado com o objetivo de fornecer uma experiência interativa e fluida, onde os visitantes podem navegar entre páginas sem recarregar o navegador.

---

## **Arquitetura**

### Estrutura de Diretórios

```plaintext
museu-ohary/
├── index.html            # Entrada principal da aplicação
├── js/
│   ├── config.js         # Configurações globais
│   ├── gerenciadorRoute.js # Gerenciador de rotas SPA
│   ├── MenuComponent.js  # Componente principal do menu
│   ├── MenuItemComponent.js # Itens individuais do menu
│   ├── home.js           # Página inicial
│   ├── AboutPage.js      # Página "Sobre"
│   ├── ContactPage.js    # Página "Contato"
│   ├── Exposicao.js      # Página de Exposição
│   ├── footer.js         # Componente do rodapé
├── css/
│   ├── styles.css        # Estilos globais
└── README.md             # Documentação do projeto
```

---

## **Rotas e Navegação**

### Roteador

O roteador é responsável por controlar a navegação sem recarregar a página.

- Arquivo: `gerenciadorRoute.js`
- Eventos usados:
  - `popstate`: Detecta mudanças na URL.
  - `click`: Intercepta cliques em links `<a>` para navegar sem recarregar a página.

### Rotas Configuradas

| Rota           | Página Correspondente | Descrição                             |
|----------------|-----------------------|-------------------------------------|
| `/`            | HomePage             | Página inicial do Museu Ohary.       |
| `/exposicao`   | ExposicaoPage        | Lista de obras de arte em 3D.        |
| `/about`       | AboutPage            | Informações sobre o museu.           |
| `/contact`     | ContactPage          | Formulário de contato.               |

---

## **Componentes**

### **MenuComponent**

- **Descrição:** Cria o menu de navegação principal.
- **Propriedades:**
  - `menuItems`: Array de itens do menu.
  - `title`: Título exibido no topo do menu.
  - `subtitle`: Subtítulo exibido abaixo do título.
- **Responsivo:** Inclui um botão "☰" para dispositivos móveis.

### **MenuItemComponent**

- **Descrição:** Representa um item individual no menu.
- **Propriedades:**
  - `label`: Texto exibido no menu.
  - `icon`: Ícone associado ao item.
  - `onClick`: Função executada ao clicar no item.

### **HomePage**

- **Descrição:** Página inicial com informações e destaque de obras.

### **ExposicaoPage**

- **Descrição:** Exibe uma galeria de obras de arte em 3D.
- **Recursos:** Interatividade para explorar os modelos.

### **ContactPage**

- **Descrição:** Formulário para os visitantes entrarem em contato.
- **Validação:** Valida os campos de entrada antes do envio.

### **Footer**

- **Descrição:** Rodapé fixo com informações do museu.

---

## **Estilização**

O projeto utiliza CSS puro com um foco em design responsivo e gradientes modernos.  
- **Arquivo principal:** `styles.css`
- **Classes importantes:**
  - `.menu-container`: Define o estilo do menu.
  - `.menu-item`: Estilo para os itens individuais.
  - `.menu-active`: Indica o item selecionado.

### **Exemplo de Gradiente**

```css
.bg-gradient-to-br {
    background: linear-gradient(to bottom right, #4CAF50, #2196F3);
}
```

---

## **Como Contribuir**

### Passo a Passo

1. **Fork o Repositório**  
   Crie um fork do projeto clicando em "Fork" no GitHub.

2. **Clone o Repositório**  
   Clone o repositório na sua máquina:
   ```bash
   git clone https://github.com/seu-usuario/museu-ohary.git
   cd museu-ohary
   ```

3. **Crie um Branch**  
   Crie um branch para sua contribuição:
   ```bash
   git checkout -b feature/nova-funcionalidade
   ```

4. **Teste Suas Alterações**  
   Certifique-se de que suas alterações estão funcionando corretamente.

5. **Envie as Alterações**  
   Submeta suas alterações para revisão:
   ```bash
   git push origin feature/nova-funcionalidade
   ```

6. **Abra um Pull Request**  
   Abra um Pull Request no repositório principal.

---

## **FAQ**

### **1. Como configurar o ambiente local?**
Use um servidor como `live-server` ou `http-server` para rodar o projeto localmente.

### **2. O que acontece ao acessar uma rota inválida?**
Ao acessar uma rota não registrada, o sistema exibirá um erro no console ou redirecionará para uma rota de fallback.

### **3. Posso adicionar novos componentes?**
Sim, siga a estrutura modular existente ao criar novos componentes.

---

Esta Wiki pode ser ampliada conforme necessário, adicionando seções para **testes**, **problemas conhecidos**, ou **melhores práticas** no desenvolvimento do projeto.