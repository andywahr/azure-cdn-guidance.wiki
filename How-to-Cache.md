For your assets to be cached, they must respond with the appropriate [Cache Headers](https://github.com/andywahr/azure-cdn-guidance/wiki/Cache-Headers).  Either your Origin has to respond with these Headers or you need to configure the Azure CDN Endpoint to augment or override them:
* [Microsoft, Standard Verizon, or Standard Akamai Provider](https://docs.microsoft.com/en-us/azure/cdn/cdn-caching-rules-tutorial)
* [Premium Verizon](https://docs.microsoft.com/en-us/azure/cdn/cdn-verizon-premium-rules-engine)

For troubleshooting, please refer to the [Troubleshooting Guide](https://github.com/andywahr/azure-cdn-guidance/wiki/CDN-Cache-Troubleshooting-Guide)
