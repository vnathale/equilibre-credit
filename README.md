# Landing Page - Limpeza de Nome

Uma landing page moderna e otimizada para conversão, focada em prospecção de clientes interessados em limpeza de nome e recuperação de crédito.

## 🚀 Características

- **Design Moderno**: Interface limpa e profissional com gradientes e animações
- **Responsivo**: Funciona perfeitamente em desktop, tablet e mobile
- **Otimizada para Conversão**: Estrutura focada em capturar leads
- **Animações Suaves**: Elementos animados para melhor engajamento
- **Formulário Inteligente**: Validação e feedback visual
- **Modal Interativo**: Popup para captura de leads
- **SEO Friendly**: Estrutura semântica e meta tags

## 📁 Estrutura do Projeto

```
├── index.html          # Página principal
├── styles.css          # Estilos CSS
├── script.js           # Funcionalidades JavaScript
└── README.md           # Este arquivo
```

## 🎨 Seções da Landing Page

1. **Header**: Navegação fixa com logo e links
2. **Hero**: Seção principal com título impactante e CTA
3. **Problemas**: Dores do cliente (cartão negado, financiamento recusado, etc.)
4. **Benefícios**: O que o cliente ganha com o nome limpo
5. **Como Funciona**: Processo em 4 etapas
6. **Depoimentos**: Social proof com casos de sucesso
7. **CTA Final**: Call-to-action para conversão
8. **Footer**: Informações de contato e links úteis

## ⚙️ Personalização

### 1. Informações da Empresa

Edite o arquivo `index.html` e altere:

- **Nome da empresa**: Substitua "LimpeSeuNome" pelo nome da sua empresa
- **Telefone**: Altere "(11) 99999-9999" pelo seu número
- **E-mail**: Mude "contato@limpesenome.com" pelo seu e-mail
- **WhatsApp**: No arquivo `script.js`, linha 108, altere o número do WhatsApp

### 2. Cores e Visual

No arquivo `styles.css`, você pode personalizar:

```css
/* Cores principais */
--primary-color: #2563eb;      /* Azul principal */
--secondary-color: #fbbf24;    /* Amarelo/dourado */
--success-color: #10b981;      /* Verde */
--danger-color: #ef4444;       /* Vermelho */
```

### 3. Conteúdo

Personalize os textos em `index.html`:

- **Títulos e subtítulos**: Adapte para sua proposta de valor
- **Estatísticas**: Altere os números conforme seus resultados reais
- **Depoimentos**: Substitua por casos reais de clientes
- **Problemas e benefícios**: Adapte às necessidades do seu público

### 4. Formulário de Captura

O formulário captura:
- Nome completo
- E-mail
- WhatsApp
- Situação atual

Para integrar com seu sistema de leads, edite a função no `script.js`:

```javascript
// Substitua este trecho por sua integração real
setTimeout(() => {
    // Aqui você pode integrar com:
    // - Google Sheets
    // - CRM (HubSpot, Salesforce, etc.)
    // - E-mail marketing (Mailchimp, ConvertKit, etc.)
    // - WhatsApp Business API
    console.log('Lead captured:', data);
}, 1500);
```

## 🔧 Integrações Recomendadas

### Google Sheets
```javascript
// Exemplo de integração com Google Sheets
const formData = new FormData(form);
fetch('SUA_URL_DO_GOOGLE_APPS_SCRIPT', {
    method: 'POST',
    body: formData
});
```

### WhatsApp Business
```javascript
// Integração com WhatsApp Business API
const message = `Novo lead: ${data.nome} - ${data.telefone}`;
fetch('SUA_URL_WHATSAPP_API', {
    method: 'POST',
    body: JSON.stringify({ message, phone: data.telefone })
});
```

### E-mail Marketing
```javascript
// Exemplo para Mailchimp
fetch('https://us1.api.mailchimp.com/3.0/lists/LIST_ID/members', {
    method: 'POST',
    headers: {
        'Authorization': 'Bearer YOUR_API_KEY',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        email_address: data.email,
        status: 'subscribed',
        merge_fields: {
            FNAME: data.nome.split(' ')[0],
            PHONE: data.telefone
        }
    })
});
```

## 📱 Responsividade

A landing page é totalmente responsiva e funciona em:

- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: 320px - 767px

## 🚀 Deploy

### Opções de Hospedagem

1. **Netlify** (Recomendado)
   - Arraste a pasta para netlify.com
   - Deploy automático

2. **Vercel**
   - Conecte seu repositório GitHub
   - Deploy automático

3. **GitHub Pages**
   - Faça push para um repositório
   - Ative GitHub Pages nas configurações

4. **Hospedagem Tradicional**
   - Faça upload via FTP
   - Configure domínio personalizado

## 📊 Métricas e Analytics

Adicione Google Analytics ou Facebook Pixel:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>

<!-- Facebook Pixel -->
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

## 🔒 Segurança e LGPD

- O formulário não armazena dados sensíveis
- Implemente HTTPS em produção
- Adicione política de privacidade
- Considere adicionar checkbox de consentimento LGPD

## 📈 Otimizações para Conversão

1. **Teste A/B**: Experimente diferentes títulos e CTAs
2. **Heatmaps**: Use Hotjar ou similar para análise de comportamento
3. **Speed Test**: Mantenha a página rápida (Google PageSpeed Insights)
4. **Mobile First**: Priorize a experiência mobile
5. **Social Proof**: Adicione mais depoimentos e casos de sucesso

## 🛠️ Suporte

Para dúvidas ou personalizações específicas:

1. Verifique a documentação
2. Teste em diferentes dispositivos
3. Valide a acessibilidade
4. Otimize para SEO

## 📄 Licença

Este projeto é de uso livre para fins comerciais e pessoais.

---

**Dica**: Mantenha backups regulares e teste sempre antes de fazer alterações em produção!
