# Política de Privacidade e Termos de Uso - Vende

Este diretório contém a página web com a **Política de Privacidade** e os **Termos de Uso** do aplicativo **Vende**.

## 📁 Estrutura de Arquivos

```
legal/
├── index.html      # Página principal com sistema de abas
├── styles.css      # Estilos CSS modernos e responsivos
├── script.js       # JavaScript para funcionalidade das abas
├── logo-app.png    # Logo do aplicativo
├── privacy.html    # Redireciona para index.html#privacy
├── terms.html      # Redireciona para index.html#terms
└── README.md       # Este arquivo
```

## 🚀 Como Usar

### Opção 1: GitHub Pages

1. Faça commit e push deste diretório para o seu repositório
2. No GitHub, vá em Settings > Pages
3. Configure a source como `/legal` (ou `/root` dependendo da estrutura)
4. A página estará disponível em algo como: `https://seu-usuario.github.io/seu-repo/legal/`

### Opção 2: Servidor Local

1. Abra o arquivo `index.html` diretamente no navegador
2. Ou use um servidor local:
   ```bash
   # Com Python
   python -m http.server 8000
   
   # Com Node.js (http-server)
   npx http-server legal
   ```

## 🎨 Características

-- ✅ Design moderno e responsivo com **cores alinhadas ao app Vende**
- ✅ **Logo do aplicativo** exibida no header
- ✅ Sistema de abas para alternar entre Política de Privacidade e Termos de Uso
- ✅ **Links diretos** para cada documento (#privacy e #terms)
- ✅ **Páginas separadas** (privacy.html e terms.html) que redirecionam para a aba correta
- ✅ Animações suaves
- ✅ Compatível com dispositivos móveis
- ✅ Seções sobre anúncios (Google AdMob / Google Mobile Ads), quando aplicável
- ✅ Seções sobre serviços de terceiros usados pelo app (Firebase, etc.)

## 📝 Personalização

### Alterar Cores

Edite as variáveis CSS no arquivo `styles.css`:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    /* ... */
}
```

### Alterar Informações de Contato

Edite as seções de contato no arquivo `index.html`:

```html
<p>WhatsApp: <a href="https://wa.me/5599991345738">+55 99 99134-5738</a></p>
```

## 🔗 Links Importantes

### Links Diretos para os Documentos

- **Política de Privacidade**: `.../legal/#privacy` ou `.../legal/privacy.html`
- **Termos de Uso**: `.../legal/#terms` ou `.../legal/terms.html`

### Links Externos

- **Política do Google**: https://policies.google.com/privacy
- **Como o Google usa dados para anúncios**: https://policies.google.com/technologies/ads
- **Firebase Privacy & Security**: https://firebase.google.com/support/privacy
- **RevenueCat Privacy (se aplicável)**: https://www.revenuecat.com/privacy

## 📱 Integração com o App

No seu aplicativo Flutter, você pode abrir esta página usando:

```dart
import 'package:url_launcher/url_launcher.dart';

// Abrir Política de Privacidade
void openPrivacyPolicy() async {
  const url = 'https://seu-usuario.github.io/seu-repo/legal/#privacy';
  // ou: const url = 'https://seu-usuario.github.io/seu-repo/static-page/privacy.html';
  if (await canLaunchUrl(Uri.parse(url))) {
    await launchUrl(Uri.parse(url), mode: LaunchMode.externalApplication);
  }
}

// Abrir Termos de Uso
void openTermsOfService() async {
  const url = 'https://seu-usuario.github.io/seu-repo/legal/#terms';
  // ou: const url = 'https://seu-usuario.github.io/seu-repo/static-page/terms.html';
  if (await canLaunchUrl(Uri.parse(url))) {
    await launchUrl(Uri.parse(url), mode: LaunchMode.externalApplication);
  }
}
```

## 📄 Licença

Este projeto é parte do aplicativo **Vende**.

---

**Desenvolvido com ❤️ pela equipe Class A**

