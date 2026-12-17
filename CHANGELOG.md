# Changelog

## 0.2.0 (@x402jp/delivery-receipt-seller, @x402jp/delivery-receipt-verify)

### Security

- **0.1.x の再取得は、確定済みの取引を持つ第三者に通る。** 再取得の本人確認が、支払いヘッダの署名の検証だけだったため。
  支払いヘッダは決済後にチェーン上から組み立て直せる。Solana は確定済みの取引をワイヤ形式に戻せば `payload.transaction` になり、
  EVM は `transferWithAuthorization` の calldata に from・to・value・validAfter・validBefore・nonce・v・r・s がすべて載る。
  チェーンを読める誰もが、決済した買い手の代わりに再取得の期間（既定 7 日）のあいだ有料の本文を取れた。記録が無いときのオンチェーン経路も同じ。
- 0.2.0 は、再取得のたびに支払ったウォレットの鍵で新しく署名した **`X-Payment-Refetch-Proof`** を必須にする（docs/spec.md §5.4）。
  無い・壊れている・他人の鍵・時刻が ±300 秒の外なら `402 refetch_refused`（detail は `proof_missing` / `proof_malformed` / `proof_signer_mismatch` / `proof_expired`）。

### Changed

- seller: Solana の配送記録の `payer` を、買い手の署名ではなく買い手のアドレスにした。0.1.x が書いた記録（`payer` が署名）も、
  再取得の期間のあいだは読める（`payer` と一致する署名の署名者を買い手とみなす）。
- seller: `solanaPayerSigners()`（アドレスと署名の組）、`verifySolanaMessage()`、`verifyEvmMessage()` を追加。
  手数料支払者の署名は買い手候補に入れない。
- seller: `RefetchRequest.proof` を追加。`withDeliveryReceipts()`（Web）と `receiptRefetch()`（Express）は `X-Payment-Refetch-Proof` を読み、ハンドラには渡さない。
- seller: `/.well-known/x402-receipt.json` に `refetch_proof_header` を追加。
- verify: `refetch()` に `signProof`（必須）と `resource`（任意。署名に入れる resource。既定は `expectResource`、無ければ `url`）を追加。
  `REFETCH_PROOF_HEADER`・`REFETCH_PROOF_VERSION`・`REFETCH_PROOF_MAX_SKEW_S`・`refetchProofMessage()`・`encodeRefetchProof()`・`decodeRefetchProof()` を追加。

### 移行

1. **売り手**: `@x402jp/delivery-receipt-seller` を 0.2.0 に上げる。CORS の `Access-Control-Allow-Headers` に
   `X-Payment-Refetch-Proof` を足す（ブラウザから再取得させる場合）。上げた時点から、Proof の無い再取得は 402 になる。
2. **買い手**: `@x402jp/delivery-receipt-verify` を 0.2.0 に上げ、`refetch()` に `signProof` を渡す。
   Solana はウォレットのメッセージ署名（Phantom の `signMessage`）を base58 で、EVM は `personal_sign`（viem の `signMessage({ message: { raw } })`）を返す。
   署名する resource は初回のレシートの `resource`（`resource` 引数で渡す）。
3. verify を単一ファイルでコピーして使っている場合は、`refetchProofMessage()` と `X-Payment-Refetch-Proof` の付け方を同じにする。
