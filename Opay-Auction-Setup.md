**Opay Auction Setup – Bản thiết kế hoàn chỉnh** được **tối ưu riêng cho ví OlymPay Internal Wallet**, đồng thời vẫn **tương thích MetaMask** khi cần.

Mục tiêu:
👉 **Gasless auction setup cho user OlymPay**
👉 **An toàn – chống race condition – dễ debug – dễ mở rộng**

---

# 🏛️ OPAY AUCTION SETUP

### (Optimized for OlymPay Internal Wallet)

---

## I. Kiến Trúc Tổng Thể

```
User (My NFTs Page)
        │
        ▼
Auction Setup UI
        │
        ▼
Auction Orchestrator API
        │
        ├── Ownership Validator (On-chain)
        ├── Auction State Guard (Firebase)
        ├── Parameter Validator
        ├── MetaTx Service (OlymPay)
        ├── Approval Service
        ├── Deposit Executor
        └── Auction Persistence Layer
```

---

## II. Luồng Chuẩn Cho OlymPay Internal Wallet (Gasless)

> Đây là **happy-path chính** của Opay Auction

```
Click Auction Setup
        ↓
Ownership Check
        ↓
Active Auction Guard
        ↓
Sign EIP-712 (User)
        ↓
Server Execute MetaTx
        ↓
NFT Approve (MetaTx)
        ↓
Deposit NFT
        ↓
Save Firebase
        ↓
Auction Active
```

---

## III. Auction Orchestrator (Core Service)

### 1. Entry API (Single Source of Truth)

```http
POST /api/opay/auction/setup
Authorization: Bearer <OlymPay JWT>
```

```ts
interface AuctionSetupRequest {
  contractAddress: string
  tokenId: string
  startingPrice: string
  minIncrement: string
  durationDays: number
  currency: 'NATIVE COIN' | 'USDT' | 'OPAY'
}
```

---

## IV. Step-by-Step Implementation

---

## 1️⃣ Ownership & Wallet Resolution

### 1.1 Resolve Seller Identity

```ts
const sellerContext = {
  walletType: 'INTERNAL', // or METAMASK
  address: internalWallet.address,
  userId
}
```

> ⚠️ **Rule**
> Auction với Opay **CHỈ CHO PHÉP**:

* NFT thuộc **Internal Wallet**
* Không cho relayer / escrow wallet

---

### 1.2 Ownership Check (Hard Gate)

```ts
const owner = await publicClient.readContract({
  address: nft,
  abi: ERC721_ABI,
  functionName: 'ownerOf',
  args: [tokenId]
})

if (owner.toLowerCase() !== sellerContext.address.toLowerCase()) {
  throw new Error('NFT_NOT_OWNED_BY_OPAY_WALLET')
}
```

---

## 2️⃣ Active Auction Guard (Race Condition Shield)

### 2.1 Firebase Transaction Lock

```ts
await firestore.runTransaction(async tx => {
  const ref = auctionRef(nft, tokenId)

  const snap = await tx.get(ref)
  if (snap.exists && snap.data().status === 'active') {
    throw new Error('AUCTION_ALREADY_EXISTS')
  }

  tx.set(ref, { status: 'pending' })
})
```

> ✅ **Chống double-click / multi-tab / bot**

---

## 3️⃣ Parameter Canonicalization

```ts
const startTime = now()
const endTime = startTime + durationDays * DAY

assert(startingPrice > 0)
assert(minIncrement > 0)
assert(endTime > startTime)
```

---

## 4️⃣ Meta-Transaction Flow (OlymPay Core)

### 4.1 Nonce Management (Critical)

```ts
const nonce = await forwarder.getNonce(seller)
const deadline = now() + 10 * 60 // 10 phút
```

---

### 4.2 Client: Sign EIP-712

```ts
message = {
  factory,
  seller,
  nft,
  tokenId,
  startTime,
  endTime,
  startingBid,
  minIncrement,
  nonce,
  deadline
}
```

✔️ **User không tốn gas**
✔️ **Không expose private key**

---

### 4.3 Server: Execute MetaTx

```ts
await forwarder.executeCreateAuction(
  factory,
  seller,
  nft,
  tokenId,
  startTime,
  endTime,
  startingBid,
  minIncrement,
  nonce,
  deadline,
  signature
)
```

> 🔐 **Security Layer**

* Nonce one-time
* Deadline enforced
* Seller address fixed

---

## 5️⃣ NFT Approval Strategy (OlymPay Only)

### 5.1 Approve via MetaTx (No Fallback)

```ts
approveNFTInternal(
  nft,
  tokenId,
  auctionAddress
)
```

❌ Không dùng PRIVATE_KEY approve
❌ Không approve global operator

---

### 5.2 Approval Verification

```ts
const approved = await nft.getApproved(tokenId)
assert(approved === auctionAddress)
```

---

## 6️⃣ NFT Deposit Execution

### 6.1 Deposit Safety Check

```ts
const owner = await nft.ownerOf(tokenId)
assert(owner === seller)
```

---

### 6.2 Deposit Call

```ts
auction.depositNFT()
```

> Sau bước này:

* NFT thuộc Auction Contract
* Seller không thể rug

---

## 7️⃣ Firebase Finalization (Atomic)

```ts
const auctionDoc = {
  nft,
  tokenId,
  auctionAddress,
  seller,
  startingPrice,
  minIncrement,
  duration,
  chainId,
  currency,
  walletType: 'OPAY_INTERNAL',
  status: 'active',
  createdAt
}
```

### Retry-safe + Idempotent

```ts
if (!exists(auctionAddress)) {
  save()
}
```

---

## V. Failure Handling Matrix

| Stage         | Failure         | Action         |
| ------------- | --------------- | -------------- |
| Ownership     | NFT transferred | Abort + unlock |
| Auction Guard | Race            | Reject         |
| MetaTx        | Nonce used      | Retry          |
| Approve       | Reverted        | Rollback       |
| Deposit       | Owner mismatch  | Abort          |
| Firebase      | Timeout         | Retry          |

---

## VI. Monitoring & Observability

### Critical Metrics

* `opay_auction_success_rate`
* `meta_tx_fail_nonce`
* `approve_failures`
* `deposit_latency_ms`

### Logs (Correlation ID)

```
AUCTION_SETUP_START
OWNERSHIP_OK
META_TX_SIGNED
META_TX_EXECUTED
NFT_APPROVED
NFT_DEPOSITED
AUCTION_ACTIVATED
```

---

## VII. UX Recommendations (Rất Quan Trọng)

* Stepper UI (7 bước)
* Progress bar
* Error code + hint:

  * `NFT_NOT_OWNED`
  * `ACTIVE_AUCTION_EXISTS`
  * `META_TX_EXPIRED`

---

## VIII. Kết Luận

✅ **Opay Auction Setup** nên được xem là:

> **Một orchestration service chứ không phải 1 API call đơn lẻ**

### Điểm mạnh của thiết kế này:

* Gasless 100% cho user
* Chống race condition
* Không lộ private key
* Chuẩn hoá cho mở rộng (Dutch / Sealed bid sau này)

---
