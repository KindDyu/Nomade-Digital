> A privacidade financeira é um direito. Este guia reúne recursos para quem busca **soberania, dinheiro incensurável e o menor rastro de vigilância possível**.

<h1 align="center" id="Índice">§ | Índice</h1>

1. [Introdução](#introducao)
2. [Carteiras](#carteiras)
3. [Comprando criptomoedas](#comprando)

<h1 align="center" id="introducao">01 | Introdução</h1>

## O que é KYC?

> [!IMPORTANT]
> KYC significa *Know Your Customer* (Conheça seu cliente), um processo projetado para proteger instituições financeiras contra fraude, corrupção, lavagem de dinheiro e financiamento ao terrorismo.
>
> A realidade é que o KYC é um **ataque direto à nossa privacidade** e coloca a sociedade em desvantagem contra os governos. **Os criminosos de fato não se importam com políticas de KYC**. Eles sabem perfeitamente como evitá-las, usando empresas de fachada, laranjas e bancos cúmplices. Na verdade, a maioria deles usa o sistema fiduciário e nem mesmo precisa de criptomoedas.

— [KYCnot.me ↗](https://kycnot.me/about#what-is-kyc) [Traduzido do inglês]

## Por que apenas Bitcoin e Monero?

> [!IMPORTANT]
> **Bitcoin:** É a centelha inicial da moeda descentralizada. Um projeto sólido com uma comunidade forte. É a criptomoeda mais conhecida e difundida.
>
> **Monero:** Se você busca dinheiro digital verdadeiramente privado, o Monero é a escolha. Foi projetado para a privacidade, funciona como dinheiro físico em espécie (fungível), conta com taxas baixas e é apoiado por uma comunidade dedicada e de longa data.

— [KYCnot.me ↗](https://kycnot.me/about#why-only-bitcoin-and-monero) [Traduzido do inglês]

<h1 align="center" id="carteiras">02 | Carteiras</h1>

### On-Chain · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#1-on-chain)
> [!NOTE]
> Transações registradas diretamente na blockchain do Bitcoin e protegidas pelo consenso de Proof of Work. Os blocos são produzidos, em média, a cada 10 minutos, mas o tempo de confirmação e as taxas variam conforme as condições da rede.

- [BlueWallet](https://bluewallet.io/)

### Lightning · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#2-lightning-network)
> [!NOTE]
> Rede de pagamentos construída sobre Bitcoin, em operação desde 2018. Os canais permitem realizar pagamentos sem registrar cada operação individualmente na blockchain; abrir ou fechar um canal pode envolver uma transação on-chain.

- [Wallet of Satoshi](https://www.walletofsatoshi.com/)
- [Phoenix Wallet](https://phoenix.acinq.co/)

### Liquid · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#3-liquid-network)
> [!NOTE]
> Sidechain do Bitcoin criada em 2018 e operada por uma federação de empresas. O L-BTC é usado para movimentar valor e pagar taxas na rede, que também suporta outros ativos. Confidential Transactions podem ocultar valores e tipos de ativo, mas não tornam toda a atividade invisível.

- [Blockstream Green](https://blockstream.com/app)
- [AQUA Wallet](https://aqua.net/)
- [SideSwap](https://sideswap.io/)

### Spark · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#4-spark)
> [!NOTE]
> Infraestrutura de pagamentos sobre Bitcoin que usa mecanismos de assinatura distribuída, incluindo FROST. As garantias dependem da implementação, dos operadores participantes e da carteira utilizada.

- [DepixWallet](https://depixwallet.com/)

### Ark · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#5-ark)
> [!NOTE]
> Protocolo de pagamentos que utiliza VTXOs, ou UTXOs virtuais, e rodadas coordenadas. O usuário não precisa administrar um canal Lightning tradicional, mas o funcionamento depende de um servidor ou operador.

### DePix · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#6-depix)
> [!NOTE]
> Ativo emitido na Liquid Network. Carteiras compatíveis com a [Liquid](#liquid--saiba-mais-) podem armazenar e transacionar DePix.

### Monero · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#7-monero)
> [!NOTE]
> Criptomoeda com blockchain própria e Proof of Work, usando o algoritmo RandomX. A privacidade é integrada por padrão: assinaturas em anel ocultam qual saída foi gasta, endereços furtivos dificultam identificar o destinatário e RingCT esconde os valores. Os blocos são produzidos, em média, a cada dois minutos. Isso não garante anonimato absoluto: dados externos e metadados de rede ainda podem revelar informações.

- [Monero.com](https://monero.com/)
- [Monerujo](https://www.monerujo.app/)

### Multi-wallet
> [!NOTE]
> Aplicativos que integram múltiplas camadas (On-Chain, Lightning, Liquid) ou diferentes blockchains em uma única interface. Permitem gerenciar contas e sementes independentes, além de frequentemente oferecerem trocas (swaps) entre redes. A conveniência de centralizar a gestão pode trazer trade-offs de complexidade e maior dependência de serviços de roteamento ou terceiros para certas camadas.
- [Satsails](https://www.satsails.com/)
- [Unstoppable](https://unstoppable.money/)
- [Cake Wallet](https://cakewallet.com/)

<!--
### Hardware Wallets
> [!NOTE]
> Dispositivos físicos que armazenam as chaves privadas offline e assinam transações sem expor as chaves a um computador ou celular conectado à internet. A transação é preparada em uma carteira de software (watch-only), enviada ao dispositivo para confirmação e assinatura, e só então é transmitida à rede. A segurança depende do chip seguro (secure element), do firmware e do modelo de comunicação (USB, Bluetooth, QR code, microSD). Firmware fechado amplia a superfície de confiança; firmware aberto permite auditoria independente.

- [Trezor Safe 3](https://trezor.io/pt-br/trezor-safe-3) (R$ 233)
- [Trezor Safe 5](https://trezor.io/pt-br/trezor-safe-5) (R$ 476)
- [Trezor Safe 7](https://trezor.io/pt-br/trezor-safe-7) (R$ 1,072)
- [Ledger Nano S Plus](https://shop.ledger.com/pt/products/ledger-nano-s-plus) (R$ 287)
- [Ledger Nano Gen5](https://shop.ledger.com/pt/pages/ledger-nano-gen5) (R$ 1.049)
- [Ledger Flex](https://shop.ledger.com/pt/pages/ledger-flex) (R$ 1.459)
-->

<h1 align="center" id="comprando">03 | Comprando criptomoedas</h1>

## A Receita Federal não é o problema: o verdadeiro problema são os vazamentos de dados
A Receita Federal, por si só, não representa uma ameaça imediata. Eventualmente, você poderá ser cobrado por multas ou solicitado a cumprir algumas obrigações que não comprometem sua liberdade pessoal. O real problema reside nos vazamentos de dados que ocorrem anualmente. Assim que é publicada a declaração anual da Receita Federal, ocorre um vazamento sistemático de todos esses dados, permitindo que criminosos os utilizem para golpes online em qualquer lugar.

**Exemplos históricos incluem:**
- 2021: [“Vazamento pode ser o mais lesivo do Brasil”, segundo especialista ↗](https://www.infomoney.com.br/consumo/223-milhoes-de-cpfs-vazamento-pode-ser-o-mais-lesivo-do-brasil-diz-especialista/) **(Infomoney)**
- 2021: [Base com informações de 223 milhões de brasileiros vendida por R$ 95 mil ↗](https://www.eset.com/blog/pt/miscellaneous/base-com-informacoes-de-223-milhoes-de-brasileiros-e-vendida-por-r-95-mil/) **(ESET)**
- 2026: [PF investiga obtenção ilícita e vazamento de dados da Receita Federal ↗](https://www.gov.br/pf/pt-br/assuntos/noticias/2026/04/policia-federal-investiga-obtencao-ilicita-e-vazamento-de-dados-da-receita-federal) **(Governo)**

Mesmo quando você declara corretamente, com todos os detalhes precisos, isso pode se transformar em uma oportunidade para criminosos explorarem seus dados.

O Bitcoin é uma arma! Ele pode servir pra você atacar alguém, financiar um negócio ou simplesmente se defender — seja de um governo opressor ou de confisco. E olha que, igual a qualquer arma que protege a sua família, se você não souber usar direito, pode muito bem dar um tiro no pé... ou acertar a própria família e se ferrar muito mais ainda.

Para parar de ser vítima e começar a ser o atirador, siga este roteiro. Sem desculpas.

## Pronto para começar?
- [Depix.Online e DepixSwap ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Comprando-Bitcoin#depixonline-e-depixswap)
