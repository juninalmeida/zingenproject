# 🎤 Zingen - Landing Page de Karaokê

![Zingen Preview](assets/smartphons.png)

## 📋 Sobre o Projeto

**Zingen** é uma landing page moderna para um aplicativo de karaokê, desenvolvida seguindo princípios de design system e arquitetura CSS modular. O projeto apresenta uma interface responsiva que se adapta perfeitamente a dispositivos móveis e desktop, utilizando HTML5 semântico e CSS moderno com variáveis customizadas.

> **Nota:** Este projeto foi desenvolvido como parte do curso da **Rocketseat**. O design original foi elaborado pela equipe Rocketseat no Figma, e eu como aluno executei a implementação em código.

---

## 🎯 Funcionalidades

- ✅ **Design Responsivo** - Adaptado para mobile e desktop
- ✅ **Arquitetura CSS Modular** - Sistema de Design Tokens implementado
- ✅ **Performance Otimizada** - Carregamento condicional de estilos
- ✅ **Acessibilidade** - Aria-labels e HTML semântico
- ✅ **Sistema de Design Consistente** - Variáveis CSS reutilizáveis
- ✅ **Tipografia Moderna** - Google Fonts (Inter)
- ✅ **Animações Sutis** - Hover effects e transições

---

## 🛠️ Tecnologias Utilizadas

### **Frontend**
- **HTML5** - Estrutura semântica e moderna
- **CSS3** - Estilização avançada com:
  - CSS Custom Properties (Variáveis CSS)
  - CSS Nesting
  - Media Queries
  - Pseudo-elementos (`::before`, `::after`)
  - Gradients e animações

### **Design & Assets**
- **Google Fonts** - Fonte Inter
- **SVG** - Ícones e ilustrações vetoriais
- **PNG** - Imagens otimizadas

---

## 🎨 Design System

### **Cores**
```css
--bg-color: #09090B           /* Fundo principal */
--surface-color: #18181B      /* Superfície de cards */
--stroke-color: #27272A       /* Bordas */
--text-color-secondary: #A1A1AA /* Texto secundário */
--text-color-primary: #F4F4F5  /* Texto principal */
--brand-color-primary: #F7B733 /* Amarelo brand */
--brand-color-secondary: #FC4A1A /* Laranja brand */
```

### **Tipografia**
- **Fonte:** Inter
- **Pesos:** 400 (Regular), 500 (Medium), 800 (Extra Bold)
- **Escala:** 0.875rem → 4rem (Mobile: até 2.5rem, Desktop: até 4rem)

### **Espaçamentos**
- **Vertical:** --py-base, --py-lg, --py-xl
- **Horizontal:** --px-lg
- **Breakpoint:** 80em (1280px)

---

## 📁 Estrutura do Projeto

```
zingenproject/
├── index.html                 # HTML principal
├── styles/
│   ├── index.css             # Orquestrador (importa todos)
│   ├── global.css            # Variáveis e reset CSS
│   ├── utility.css           # Classes utilitárias
│   ├── buttons.css           # Sistema de botões
│   ├── header.css            # Estilos do cabeçalho
│   ├── hero.css              # Seção hero
│   ├── sections.css          # Estilos gerais de seções
│   ├── about.css             # Seção sobre
│   ├── cards.css             # Estilos de cards
│   ├── features.css          # Layout features (grid complexo)
│   ├── pricing.css           # Seção de preços
│   ├── download.css          # Seção download
│   ├── footer.css            # Rodapé
│   └── social.css            # Ícones sociais
└── assets/
    ├── icons/                # SVGs de ícones
    ├── *.svg                # Ilustrações
    └── *.png                # Imagens
```

---

## 🚀 Como Utilizar

### **1. Clone o repositório**
```bash
git clone https://github.com/juninalmeida/zingenproject.git
cd zingenproject
```

### **2. Abra no navegador**
```bash
# Simplesmente abra o arquivo index.html no navegador
# Ou utilize um servidor local:
python -m http.server 8000
# Acesse: http://localhost:8000
```

### **3. Estrutura de Desenvolvimento**

O projeto utiliza **CSS Modular** onde cada seção possui seu arquivo:

```css
/* styles/index.css - Orquestrador */
@import url(global.css);      /* 1º - Fundação */
@import url(utility.css);     /* 2º - Classes reutilizáveis */
@import url(buttons.css);     /* 3º - Sistema de botões */
/* ... demais imports */
```

---

## 🎯 Arquitetura CSS

### **1. Global.css - Design Tokens**
Define variáveis CSS (cores, tipografia, espaçamentos) que são utilizadas em todo o projeto.

### **2. Utility.css - Classes Reutilizáveis**
Contém classes utilitárias como `.container`, `.flex`, `.grid`, `.even-columns`, etc.

### **3. Componentes Específicos**
Cada seção possui seu arquivo CSS dedicado, facilitando manutenção e escalabilidade.

---

## 💡 Conceitos Técnicos Implementados

### **CSS Custom Properties**
```css
:root {
  --brand-color: #F7B733;
}
.elemento { color: var(--brand-color); }
```

### **CSS Nesting**
```css
#hero {
  h1 { /* estilos do h1 */ }
  p { /* estilos do p */ }
}
```

### **Responsive Design**
```css
@media (width >= 80em) {
  /* Estilos para desktop */
}
```

### **Seletores de Atributo**
```css
img[src*="music"] { /* seleciona todas as imagens com "music" no src */ }
```

### **Pseudo-elementos para Efeitos**
```css
.premium .card::before {
  content: "";
  background: linear-gradient(...);
  /* Bordas gradientes sem HTML extra */
}
```

---

## 📱 Responsividade

### **Mobile First**
- Breakpoint principal: **80em (1280px)**
- Mobile: Layout vertical, elementos empilhados
- Desktop: Layout horizontal, elementos lado a lado

### **Classes Responsivas**
```html
<div class="desktop-only">Visível apenas em desktop</div>
```

---

## 🎨 Destaques Técnicos

### **Sistema de Botões**
- Botões com variantes: `.btn-sm`, `.btn-md`, `.btn-lg`
- Hover effect com gradiente
- Botões com `aria-label` para acessibilidade

### **Grid Layout Avançado (Features)**
- Grid complexo apenas em desktop
- Cards posicionados estrategicamente
- Imagens sobrepostas com `position: absolute`

### **Premium Card (Pricing)**
- Efeito de borda gradiente usando pseudo-elementos
- Badge "1 mês grátis" posicionado absolutamente
- Visual destacado para plano premium

---

## 📊 Seções da Landing Page

1. **Header** - Navegação com logo e menu
2. **Hero** - Banner principal com CTA
3. **About** - Conheça o app
4. **Features** - Funcionalidades em cards
5. **Pricing** - Planos de assinatura (3 cards)
6. **Download** - Call-to-action final
7. **Footer** - Links, ícones sociais e copyright

---

## 🤝 Contribuindo

Este é um projeto educacional desenvolvido como parte do curso da **Rocketseat**. Sinta-se livre para:

- 🔍 Estudar o código
- 🎨 Experimentar modificações
- 📝 Reportar bugs ou sugestões
- 💡 Compartilhar melhorias

---

## 📝 Licença

Este projeto é parte do curso da **Rocketseat** e foi desenvolvido para fins educacionais.

---

## 👨‍💻 Desenvolvedor

**Horacio Junior**  
Desenvolvido como projeto educacional no curso da **Rocketseat**

---

<div align="center">

**Desenvolvido com ❤️ seguindo os padrões da Rocketseat**

⭐ Se este projeto te ajudou, considere dar uma estrela!

</div>

