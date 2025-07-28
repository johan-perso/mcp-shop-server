###### English version [here](https://github.com/johan-perso/mcp-shop-server/blob/main/README.md).

# MCP Shop Server

Un serveur MCP pour vous aider à faire vos achats en ligne en laissant à votre modèle d'IA le soin de trouver les meilleures offres pour vous.

Ce projet utilise [Playwright](https://playwright.dev/) pour naviguer sur les sites WEBs compatibles.

<img width="1390" height="969" alt="image" src="https://github.com/user-attachments/assets/46d5ae39-6a44-48a2-bdfb-d75851af1600" />


## Sites compatibles

- [Amazon.com](https://www.amazon.com/), [Amazon.fr](https://www.amazon.fr/), [Amazon.de](https://www.amazon.de/), [Amazon.co.uk](https://www.amazon.co.uk/), [Amazon.it](https://www.amazon.it/), [Amazon.es](https://www.amazon.es/), [Amazon.com.be](https://www.amazon.com.be/)
- [eBay.com](https://www.ebay.com/), [eBay.fr](https://www.ebay.fr/)
- [Dealabs](https://dealabs.com/), [hotukdeals](https://hotukdeals.com), [Chollometro](https://chollometro.com), [mydealz](https://mydealz.de/), [pepper.pl](https://pepper.pl/), [pepper.it](https://pepper.it/), [Pepperdeals (US)](https://www.pepperdeals.com/)

## Configurer

Vous pouvez utiliser cet exemple de configuration standard qui devrait fonctionner pour la plupart des clients MCP :

```json
{
  "mcpServers": {
    "mcp-shop-server": {
      "command": "npx",
      "args": [
        "mcp-shop-server@latest"
      ]
    }
  }
}
```

## Développement

```bash
git clone https://github.com/johan-perso/mcp-shop-server
cd mcp-shop-server

npm install
npx @modelcontextprotocol/inspector node index.js
```

## Licence

MIT © [Johan](https://johanstick.fr). [Soutenez ce projet](https://johanstick.fr/#donate) si vous souhaitez m'aider 💙
