x402frog8s — Vercel API (x402 mint endpoints)
============================================

This project provides two serverless API routes suitable for deployment on Vercel:

  - GET  /api/mint?id=<id>      -> returns HTTP 402 with x402-style payment payload
  - POST /api/confirm          -> body: { txHash, id, buyer } -> verifies USDC transfer on Base and mints via collection.mintFor(...) 

Important environment variables (set in Vercel dashboard):
  - PRIVATE_KEY       (0x... owner key used to call mintFor) — keep secret
  - BASE_RPC          (https://mainnet.base.org or your RPC provider)
  - TREASURY          (treasury address to receive USDC)
  - USDC_ADDRESS      (USDC token contract on Base)
  - COLLECTION_ADDRESS (deployed ERC-1155 contract address with mintFor(owner) function)
  - PUBLIC_URL        (https://your-vercel-app.vercel.app)

How to deploy:
  1. Create a new GitHub repo and push this project.
  2. Import the repo into Vercel (Import Project).
  3. In Vercel > Settings > Environment Variables add the variables above (PRIVATE_KEY as secret).
  4. Deploy. After deployment the endpoint will be available at:
     https://<your-app>.vercel.app/api/mint?id=1
  5. To mint: transfer 1 USDC (6 decimals) on Base to TREASURY, then call POST /api/confirm with JSON body:
     { "txHash": "0x...", "id": "1", "buyer": "0xBuyerAddress" }

Notes:
  - This code uses ethers v5.
  - COLLECTION contract must implement `function mintFor(address to, uint256 id, uint256 amount, bytes data) external` and the owner must match PRIVATE_KEY.
  - For production, require confirmations and additional checks.
