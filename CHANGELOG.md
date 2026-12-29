# Changelog

## 1.26.2 (2026-12-29)

- **The README lists all eleven hosted tools.** The hosted endpoint serves eleven tools with no key, including `insumer_ask`, which answers questions about using InsumerAPI. No tool name, description, input, output or annotation changes.

## 1.26.1 (2026-12-28)

- **Fix: the batch summary no longer counts account facts as assets not held.** The counts line of `insumer_batch_wallet_trust` kept the two apart on the held side only, so "147 not held" included account rows such as "no EIP-7702 delegation on Base". It now reads "168 checks: 12 assets held, 5 account facts present, 141 assets not held, 5 account facts not present, 5 not evaluated". The signed profiles in `structuredContent` were always right and are unchanged. No tool name, input or annotation changes.

## 1.26.0 (2026-12-28)

- **Scroll (chain ID 534352) is retired.** Scroll becomes a private network on January 6, 2027 and closes public access. The merchant token and NFT tools (`insumer_configure_tokens`, `insumer_configure_nfts`) no longer accept `chainId` 534352. `insumer_attest` takes any EVM chain ID as before; the API answers a request naming Scroll with a 400 that says why. The API now reads 36 chains, 30 of them EVM.
- **Trust profile counts follow the API.** `insumer_wallet_trust` and `insumer_batch_wallet_trust` describe 154 base checks across 26 chains in 10 dimensions, up to 175 across 28 chains in 14 with the optional wallets, and check set `2026-12-28`. The only row removed is USDT on Scroll. No tool name, output or annotation changes.

## 1.25.1 (2026-12-23)

- **The tools that read or sign accept two more ways of writing the same thing.** `null` in an optional field is read as "not given", and a whole number written as text (`chainId: "8453"`, also `decimals`, `taxon`, `limit`, `offset` and the registry's `chain`) as the number. `agentId` also takes a number. Applies to the 11 `HOSTED_TOOLS`. The merchant and payment tools are unchanged, because `null` can be a value there (`maxUnprovenDiscount`).
- **Clearer refusals.** A wrong `chainId`, `threshold`, `contractAddress` or `agentId` is answered with what the field takes, not "Invalid input". Anything that could be read two ways (a chain name, hex, a leading zero) is still refused.
- **Fix: a delegation `salt` sent as a number above 2^53 is refused.** JSON had already rounded it, so the delegation could not match. Send it as text.
- No tool name, description, output or annotation changes.

## 1.25.0 (2026-12-23)

- **New tool `insumer_ask`: ask how to use InsumerAPI.** Takes one `question` (up to 1,000 characters) and returns an answer drawn from the public documentation, with a source link. No key and no credits. The answer is generated text, not a signed result. By default it calls `POST /v1/chat`.
- **`HOSTED_TOOLS` includes `insumer_ask`** (11 tools), and `createInsumerServer` takes an `askHandler` option, so a hosted deployment can answer and count its callers itself.
- No change to the other 27 tools.

## 1.24.2 (2026-12-17)

- **`insumer_buy_key` always returns the API key string.** The tool now sends `keyDelivery: "apiKey"`. Before, it sent no `keyDelivery`, so the API's default (`"wallet"`) withheld the key whenever the Insumer Access pass minted to the buyer's wallet, and this server authenticates only with `INSUMER_API_KEY` or x402: the credits could not be spent through it. The wallet still receives the pass. No tool name, input or annotation changes; the description says the key comes back. The hosted tool set is unchanged (`insumer_buy_key` is not hosted).

## 1.24.1 (2026-12-04)

- **`insumer_configure_settings` describes `maxUnprovenDiscount` as the API defines it:** 0 = no discount without proof, 100 = the same as a proven wallet, `null` = the store default of 5%. Text only: no tool name, input, output or annotation changes.
- SKILL.md names Tempo and drops Blast in its chain list; the README links the ChatGPT plugin.

## 1.24.0 (2026-11-13)

- **Tempo (chain ID 4217) is supported; Blast (81457) is retired.** The merchant token and NFT tools (`insumer_configure_tokens`, `insumer_configure_nfts`) accept `chainId` 4217 and no longer accept 81457. `insumer_attest` takes any EVM chain ID as before; the API answers a request naming Blast with a 400 that says the network has shut down. The counts are unchanged: 37 chains, 31 of them EVM.
- **Tempo has no native coin.** The `contractAddress` description on `insumer_attest` says so: `'native'` on chain 4217 is rejected with a 400, so pass the token's contract address. No tool name, output or annotation changes.

## 1.23.2 (2026-11-11)

- Shorter npm description: the old one ran past npm's 255-character limit and was cut off mid-word. Package metadata only: no tool, input, output or annotation changes.

## 1.23.1 (2026-10-29)

- **Solana NFT conditions can name a whole collection.** The `contractAddress` description on `insumer_attest` and on the merchant NFT collection setting says what the API does since 2026-10-29: on Solana, a verified collection address is satisfied by any NFT in that collection (standard, compressed or Core), one NFT's own mint address still matches that NFT only, and an unverified collection tag never counts. Text only: no tool name, input, output or annotation changes.

## 1.23.0 (2026-10-21)

- **Key and credit purchases are paid in USDC only.** `insumer_buy_key`, `insumer_buy_credits` and `insumer_buy_merchant_credits` take `chainId` 1, 10, 56, 137, 8453, 42161, 43114 or `"solana"`; `"bitcoin"` and `"tron"` are no longer accepted, and the API refuses USDT and any other token. Receiving addresses: `0xee432065474D2C852700f74e3fD81e2Bcc16a3D4` for USDC on Ethereum, Optimism, Polygon, Base, Arbitrum and Avalanche; `0xAd982CB19aCCa2923Df8F687C0614a7700255a23` for USDC on BNB Chain, which also accepts USDC on the other EVM chains during the changeover; `8fyEGM5tRjMocKQWaVXyM2XvvnTxR3sWdrYtug2zeLX4` for USDC on Solana, with `6a1mLjefhvSJX1sEX8PTnionbE9DqoYjU6F6bNkT4Ydr` also accepted during the changeover. No Bitcoin or Tron address. `amount` is required on all three tools.
- **New `senderSignature` input.** The wallet that sent the payment signs a fixed five-line text naming the payment (domain, purpose, chain, transaction), with `personal_sign` on EVM (ERC-1271 for smart wallets) or `signMessage` on Solana. Required on every key purchase; on a credit purchase only when the key has no registered wallet yet, or with `updateWallet: true` from a different wallet. A call without it, when it is required, returns the exact text in a 400. The tool descriptions, README and SKILL.md state the text, the formats and the 403 and 503 cases.
- Unchanged: x402 pay-per-call, the hosted tool set (no hosted tool's name, description or schema changes), `insumer_confirm_payment`, and the chains the API reads, Bitcoin and Tron included.

## 1.22.0 (2026-10-19)

- **USDC payments go to InsumerAPI's new receiving addresses.** USDC on Ethereum, Base, Polygon, Arbitrum, Optimism or Avalanche is sent to `0xee432065474D2C852700f74e3fD81e2Bcc16a3D4`, and USDC on Solana to `8fyEGM5tRjMocKQWaVXyM2XvvnTxR3sWdrYtug2zeLX4`. USDT keeps the earlier addresses (`0xAd982CB19aCCa2923Df8F687C0614a7700255a23` on every EVM chain, `6a1mLjefhvSJX1sEX8PTnionbE9DqoYjU6F6bNkT4Ydr` on Solana), as does anything sent on BNB Chain. Bitcoin and Tron are unchanged. `insumer_buy_key` and the README state the address per token.
- **The x402 payment guard accepts a quote that names either the new Base address or the one quoted before this release**, so a payment wallet keeps working across the API's changeover. Every other check is unchanged: Base, USDC, the `exact` scheme and the cap.

## 1.21.1 (2026-10-13)

- **`insumer_attest` describes itself as the one operation it is.** A list of 1 to 10 conditions goes in and one signed attestation comes out, with conditions of different kinds and on different chains combined in a single call. The description states that the attestation is signed twice (ES256 and a post-quantum ML-DSA-65 signature) and when it expires. What each kind of condition takes is on the input fields: the `type` field lists the kinds, and the `delegation` field carries `failReason` and the 5 minute expiry. No tool name, input, output or annotation changes.
- README carries version and license badges, the Claude Code skill's install line from GitHub, and the current description of AsterPay.

## 1.21.0 (2026-10-08)

- **Hosted deployments state the price to the caller.** A new `hostedPricing` option, on in the HTTP runner (`node build/http.js`) and on the hosted endpoint, is for a deployment on a shared key, where the caller pays nothing. A successful `insumer_attest`, `insumer_wallet_trust` or `insumer_batch_wallet_trust` result there no longer reports the shared key's charge (`meta.creditsCharged`), which models read as a charge to the caller. In its place `meta.pricing` and a text block state what the same call costs on the caller's own API key (the credits the API charged, from $0.04 a credit) and by x402 pay-per-call (the request's price in USDC, no key), with the link to get either. The batch summary opens with "No charge to you on this hosted endpoint." instead of the credit count. The three tools' descriptions on a hosted deployment say the call is paid from a shared daily allowance. Error results carry no price. Signed payloads are unchanged, and local installs (stdio, own key or payment wallet) are unchanged.

## 1.20.3 (2026-10-07)

- README and SKILL.md state the free tier as 10 free verifications plus 100 requests a day, list USDT-TRC20 among the credit payments, and give the Merkle proof coverage (27 of the 31 EVM chains). `insumer_confirm_payment` accepts exactly the chains the API accepts for it (the seven EVM payment chains and Solana, USDC only), so a Tron chain ID is refused before any request is sent, and the README states the trust proof premium as refunded whenever no proof is delivered. Tool descriptions, README and SKILL.md carry house punctuation and present-tense wording. The self-hosted HTTP runner (`node build/http.js`) allows 100 metered calls per UTC day unless `INSUMER_DAILY_CAP` is set. No tool name or output changes.

## 1.20.2 (2026-10-07)

- Tool descriptions, README and SKILL.md state what a caller observes: `insumer_batch_wallet_trust` is faster than sequential calls, and `evm_view_call`, `ratio_to_amount` and `ratio_to_supply` run on EVM chains (`ratio_to_supply` on ERC-20 tokens). No tool name, input or output changes.

## 1.20.1 (2026-10-07)

- The batch summary's per-profile counts line keeps asset rows and account rows apart: "169 checks: 12 assets held, 5 account facts present, 147 not held, 5 not evaluated". The account dimension's facts (contract code, EIP-7702 delegation) are counted beside the assets, never added to them, so totals stay comparable across wallets and across check sets. A profile without an account dimension keeps the plain "n held" count.

## 1.20.0 (2026-10-07)

- **Adds the `account_code` condition to `insumer_attest`.** The tenth condition type checks the code state of the wallet address itself at the anchored block on an EVM chain. `expect` takes `none` (no code, a plain key account), `eip7702` (the EIP-7702 delegation designator) or `contract` (any other code); the three states are exclusive on a chain. An optional `delegate` with `eip7702` asks whether the designator points at that address. The answer is met or not met, like every type: the code and the delegation target are never returned, in any format or mode, and a supplied `delegate` is echoed in lowercase inside the signed `evaluatedCondition` as the caller's input. 1 credit, 2 with `proof: "merkle"`, which delivers an EIP-1186 account proof (subject `account_code`) whose `codeHash` is the proven value. The tool and parameter descriptions name the three proof subjects (`account_balance`, `account_code`, `delegation_revocation`) beside the subject-less ERC-20 slot proof.
- **Adds the `account` dimension to `insumer_wallet_trust` and `insumer_batch_wallet_trust`.** Two rows per chain on Ethereum, Base, Arbitrum, Optimism and Polygon: contract code at the wallet address, and an EIP-7702 delegation there. A plain key reads false on both, and which contract is never named. The descriptions carry the counts, 155 base checks across 27 chains in 10 dimensions and up to 176 across 29 chains in 14 with the optional wallets, the signed `conditionSetVersion` `2026-10-08`, and the fixed dimension order: the base dimensions first, then any of solana, xrpl, bitcoin and tron that were switched on, identical for every wallet in a batch. Account rows carry no storage proof; the trust tool's `proof` description points at the attest condition for one.
- **Enhances the batch summary.** Dimensions print in the fixed order whatever order they arrive in, so every wallet in a batch reads the same way. The account dimension's checks are reported as present rather than held, on the dimension line and in its counts. The header's signed count counts only profiles returned with both a signature and a kid, and the post-quantum kid is shown only when its signature is there too.
- README, SKILL.md and the package description carry the new condition inputs, the dimension and the counts.

## 1.19.0 (2026-10-07)

- **`insumer_batch_wallet_trust` returns a summary a model can read.** Each trust profile lists every check, tens of thousands of characters per wallet, so a ten-wallet batch was more than a model can take in from one tool result. By default the text is now a summary per wallet: the full address, profile ID, check set, expiry, the kids that signed it, the held / not held / not evaluated counts, and the checks held in each dimension. A wallet that was not signed is reported as not signed, to retry, never as a no. The complete signed profiles are returned unchanged as `structuredContent`, so a client that verifies them gets exactly what the API signed. A new optional `detail` input takes `"summary"` (the default) or `"full"`, which puts the complete signed profiles in the text as well. Choose it on the call that needs it: profiles cannot be fetched again, so a second call signs fresh profiles and is charged again. `detail` is not sent to the API and does not change the price of the call. The tool description also states that a pay-per-call (x402) payment covers every wallet in the request.
- **`insumer_list_tokens` says what the registry is:** a directory of the tokens and NFT collections listed in it. An attestation can check any token on a supported chain, and NFTs on EVM chains, Solana and XRPL, whether listed or not, so an empty result means nothing is listed under that filter, not that the token is unsupported.

## 1.18.0 (2026-10-06)

- **One credit balance.** `insumer_verify`, `insumer_acp_discount` and `insumer_ucp_discount` describe the single credit balance on the API key: a code that carries a discount costs one credit from the API key that owns the store, and a 0% result is free. A caller using another key is not charged; a caller using the owner key pays from its own balance. Stores on a licensed platform are covered by its license. Paid discount codes requested with a key other than the store's owner are subject to an hourly limit (429; the message says when to try again). `insumer_buy_merchant_credits` is kept for compatibility: a payment submitted there adds regular credits to the store owner's key at a flat 25 credits per $1, as the README states. `insumer_create_merchant` describes a new store as starting with no balance of its own; its `credits` field is the owner key's balance.
- **Core tools first.** `insumer_attest`, `insumer_compliance_templates`, `insumer_wallet_trust` and `insumer_batch_wallet_trust` are listed before `insumer_jwks` and `insumer_setup`, so a client that reads the tool list top down meets the core first. No tool changed name, inputs or behaviour.

## 1.17.1 (2026-10-05)

- **`insumer_configure_tokens` carries `alsoOn`** on partner tokens and the own token: the same token on up to 9 other networks (EVM chains and Solana; not the XRP Ledger, not a native coin). The store decides which deployments count as the same token. Each network's balance is read in that token's own decimals there, the balances are added exactly, and the tier is awarded once. A read that fails on any listed network refuses the whole check, never a partial total. When re-saving, carry each token's `alsoOn` through.

## 1.17.0 (2026-10-05)

- **Prove the wallet for a discount.** `insumer_verify`, `insumer_acp_discount` and `insumer_ucp_discount` take an optional `walletProof` (`{ message, signature }`): an EIP-4361 message signed by the EVM wallet, with URI `https://api.insumermodel.com/v1/merchants/{merchantId}`. The field's description carries the exact message to sign. A proven wallet gets the store's full discount with no daily limit, and the response says `walletProven: true`. Without a proof, the store's terms for unproven wallets apply, and `discountIfProven` shows what a proof would get. A proof that fails returns 401 and uses no credit. EVM wallets only; smart-contract wallets are not accepted yet.
- **Read the terms before calling.** `insumer_get_merchant`, `insumer_list_merchants` and `insumer_check_discount` describe `walletTerms`: what the store gives with and without proof. The free check's `totalDiscount` is what an unproven wallet gets.
- **`insumer_configure_settings` carries the store's terms for unproven wallets:** `maxUnprovenDiscount` (0 to 100, or null for the same as proven) and `maxDiscountsPerWalletPerDay` (1 to 100, or null).
- `insumer_validate_code` describes `walletProven` on a code.

## 1.16.2 (2026-10-05)

- **Tool descriptions say what `rpc_failure` means.** `insumer_attest`, `insumer_wallet_trust`, `insumer_verify`, `insumer_check_discount`, `insumer_acp_discount` and `insumer_ucp_discount` each state that an `rpc_failure` error (503) means a read did not complete, nothing was signed, and the call should be retried: it is never a "no". `insumer_batch_wallet_trust` states the same for its per-wallet error entries. `SKILL.md` carries the same guidance.
- **The merchant tools offer only the wallets the API reads.** `insumer_verify`, `insumer_check_discount`, `insumer_acp_discount` and `insumer_ucp_discount` take `wallet`, `solanaWallet` and `xrplWallet`. The Tron, Stellar and Sui wallet fields are removed from these four tools; the API never read them there. `insumer_attest` and the trust tools are unchanged.
- **`insumer_configure_nfts` carries `enabled` and `benefitType`.** A collection that was switched off stays off when its configuration is saved again, and a collection can be recognition only (`benefitType: "recognition"`, no discount).
- **`insumer_configure_tokens` carries `name` and `logo`** for each token, and `enabled` (true or false) for the own token.
- **Discounts are whole numbers.** The descriptions state that tier and NFT discounts are whole numbers from 1 to 50 and `discountCap` is a whole number from 1 to 100. The schemas already required integers.
- **XRPL `taxon` is an integer from 0 to 4294967295** on `insumer_attest` and `insumer_configure_nfts`.
- `insumer_attest` accepts a Sui coin type with type parameters, such as `0x2::coin::Coin<0x2::sui::SUI>`, up to 600 characters.

## 1.16.1 (2026-10-04)

- **XRPL currency codes are accepted in every form the API accepts.** `currency` on `insumer_attest` and on the merchant token tool takes a 3-character code, a token name of 1 to 20 printable ASCII characters, or a 40-character hex code, including codes that carry symbols. The description states that codes are case-sensitive and are sent exactly as issued.
- The README lists every tool that can answer `rpc_failure`, and describes how `insumer_batch_wallet_trust` reports a wallet whose reads did not complete.
- The MCP Registry description carries no tool count.

## 1.16.0 (2026-10-03)

- **Every tool declares an output schema.** The 27 tools share one schema describing the response envelope (`ok`, `data`, `meta`, `error`, plus `keys` for the JWKS and `message` for plain-text results), open to further fields so it stays true as endpoints grow.
- **Successful results carry `structuredContent`:** the same JSON the text content already held, parsed. The text content is unchanged, so clients that read it see no difference. Error results are unchanged.
- The `kyc` package keyword is removed. InsumerAPI reads wallet state; it is not an identity or KYC service.
- The HTTP runner answers any non-POST request with 405. A stateless server has no server-initiated stream to offer, and the SDK transport kept a GET event stream open indefinitely. (The hosted endpoint at api.insumermodel.com/mcp has had this since 2026-10-03.)

## 1.15.1 (2026-10-02)

- The MCP Registry entry lists the hosted endpoint (`https://api.insumermodel.com/mcp`, streamable HTTP) beside the npm package, and its description now says what the server does in the project's own words. No code changes.

## 1.15.0 (2026-10-02)

- **The server can be hosted.** `createInsumerServer(options)` is exported from the package root and builds a configured server for any transport; the stdio binary is unchanged (`npx -y mcp-server-insumer` behaves exactly as before). `node build/http.js` serves it over MCP streamable HTTP, stateless, for deployments that are reached by URL.
- **Hosted mode serves a subset.** `HOSTED_TOOLS` names the ten tools that make sense on a shared key with no caller identity: the signing keys, attest, compliance templates, wallet trust and batch trust, the merchant and token directories, the free discount check and code validation. Key and credit management, merchant management, discount creation and the credit balance are not served. `options.tools` sets any other list.
- **A deployment can gate metered calls.** `options.beforeMeteredCall(path)` runs before attest, trust and batch trust; returning a message refuses the call and sends nothing. The HTTP runner uses it for a per-process daily allowance (`INSUMER_DAILY_CAP`).
- `options.hideKeyMeta` drops `meta.creditsRemaining` from responses, so a shared key's balance never reaches callers of a hosted endpoint. Local installs are unchanged.
- Configuration warnings are returned from `createInsumerServer` instead of printed, so a host decides where they go. The stdio binary still prints them to stderr.
- Tests cover hosted mode: the tool subset, the cap refusal, and a free call over HTTP.

## 1.14.1 (2026-10-02)

- The MCP Registry entry moves to `com.insumermodel/insumer`, verified through the insumermodel.com domain instead of a personal GitHub account. The npm package name, the tools and the code are unchanged; `npx -y mcp-server-insumer` keeps working as before. The previous registry name, `io.github.douglasborthwick-crypto/insumer`, is deprecated with a pointer here.

## 1.14.0 (2026-10-02)

- **Pay-per-call checks every quote before signing.** With `INSUMER_PAYMENT_KEY` set, the server used to sign whatever amount, recipient and token a 402 quote named. It now signs only when the quote pays InsumerAPI's own receiving address, in USDC on Base, under the `exact` scheme, for no more than a cap: $3.00 per call by default (the largest legitimate call today), adjustable with `INSUMER_MAX_PAYMENT_USDC`. Anything else is refused and nothing is signed. A malformed cap turns pay-per-call off instead of falling back to the default; a cap below the cheapest call ($0.05) triggers a startup warning.
- **Every tool declares MCP annotations** (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`). Read-only is claimed only by tools that change nothing and spend nothing; tools that spend credits or a payment, or create records, are not read-only; tools that replace existing configuration are marked destructive.
- **Every free-text input has a format and a length limit**: wallet addresses per chain, contract addresses and coin types, transaction hashes, merchant IDs, domains, discount codes, decimal amounts, hex data. Malformed input is rejected before any request is sent; the API still validates server-side.
- Tool descriptions say what each tool does without telling the agent to call another tool, and point to llms.txt and the pricing page for counts and prices that change, instead of carrying them.
- The buy tools say plainly that they submit a transaction hash and move no funds themselves.
- The server reports its own version correctly (it said 1.13.8).
- `server.json` lists `INSUMER_PAYMENT_KEY` and `INSUMER_MAX_PAYMENT_USDC`, and marks `INSUMER_API_KEY` optional, since either credential works.
- Tests now run against the built server over MCP: the payment guard (including a live refusal with an unfunded wallet), annotations, input formats, and free live calls. `npm test`.

## 1.13.9 (2026-10-01)

- Trust profile text follows the 2026-10-01 condition-set expansion, already live on `/v1/trust` and `/v1/trust/batch`: 145 base checks across 27 chains in 9 dimensions (adds tokenized_treasuries, stablecoin_deposits, wrapped_bitcoin and names; widens stablecoins to ten issuers on 23 EVM chains, governance to eight tokens, staking to five), up to 166 across 29 chains in 13 with the optional Solana (now a 14-check dimension), XRPL (RLUSD, USDC, OUSG), Bitcoin and Tron (USDT, USD1, WBTC) wallets. Stellar and Sui wallets add no dimension; their rows sit inside base dimensions and carry `evaluated: false` when the wallet is absent. `conditionSetVersion` is described as the dated set id (`2026-10`) that names the check list run; readers log it and never reject on it. Proof mode: computed-balance rows (Aave aTokens, BUIDL) are declined with a reason and the premium refunded. Tool descriptions, per-wallet parameter text, README, SKILL.md and the package description updated; no code path changed.

## 1.13.8 (2026-09-25)

- The repository moved to the insumerapi GitHub organization: repository, security-reporting and source links point to github.com/insumerapi/mcp-server-insumer. No code changes; the registry name is unchanged.

## 1.13.7 (2026-09-25)

- README only, no code changes. The opening line states what a verifier can check: every result is signed and checkable offline against the published keys, and on EVM chains an optional Merkle proof lets the verifier check the balance against the block header without trusting the API. It no longer says no trust in the API provider is needed, which held only for the Merkle-proof case.
- Drops the closed langchain-community PR from the list of other distribution channels.

## 1.13.6 (2026-09-21)

- `insumer_configure_tokens` / `insumer_configure_nfts`: the chain field now matches what the merchant registry accepts, all 31 EVM chains (adds Taiko, Ronin, Viction and Arc) plus Solana and XRPL. Bitcoin, Tron, Stellar and Sui are no longer offered; the registry rejects them with a 400.
- `insumer_configure_tokens`: `decimals` is required (0-18). The description said "default 18", but the registry rejects a token config without it.

## 1.13.5 (2026-09-21)

- Aligns the trust profile counts with the engine as of 2026-09-21, when USDC on Arc became a trust check: 45 base checks across 26 chains in 5 dimensions (was 44 across 25), up to 50 across 28 chains in 9 dimensions with the optional wallets (was 49 across 27). The stablecoin dimension is USDC + USDT across 22 EVM chains.
- Pay-per-call: the x402 client now picks the Base entry of the quote by network, not by position. Quotes list five settlement networks since Arc was added; this client pays on Base only, as before.

## 1.13.4 (2026-09-20)

- Aligns chain counts with the engine: 37 chains, 31 EVM; NFT ownership on 33. SKILL.md lists all 37, including Arc.
- Removes Moonbeam and Moonriver, which the engine retired on 2026-09-20. The merchant onboarding set is now 27 EVM chains.
- Clarifies that `decimals` on `insumer_attest` conditions is an optional cross-check: leave it out and the token's own decimals are read from the chain. A value that differs is rejected with a 400.
- Clarifies `contractAddress`: `native` is for `token_balance` and `ratio_to_amount` only, `nft_ownership` needs the NFT contract address, and native SUI is `0x2::sui::SUI`.
- Updates the Merkle proof wording: available on 27 of the 31 EVM chains (not ZKsync Era, Sei, Viction or XDC Network).
- Updates the SKILL.md `insumer_jwks` entry: five entries over two keys, matched by `kid` or `pqKid`.

## 1.13.3 (2026-09-02)

- Adds the post-quantum companion to the README: every attest and trust response since 2026-09-01 carries `pqSig`/`pqKid` beside `sig`/`kid`, and `pqJwt` beside `jwt`. The worked example now shows a P1363 `sig` and the companion fields.
- Enhances the signing note so the preimage matches the `kid` shown: `insumer-attest-v2` signs the domain-tagged canonical preimage; `insumer-attest-v1` signs bare insertion-order JSON.
- Enhances the `insumer_jwks` tool description and README entry: five JWKS entries over two keys (three EC kids, two RFC 9964 `AKP` kids), matched by `kid` or `pqKid`, never by position.
- Strengthens the verification guidance: `insumer-verify` 1.8.1+ reports five verdicts, the post-quantum companion being the fifth.
- Aligns `server.json` with the npm version so the MCP registry entry tracks the published package. SKILL.md lists all 38 chains.
