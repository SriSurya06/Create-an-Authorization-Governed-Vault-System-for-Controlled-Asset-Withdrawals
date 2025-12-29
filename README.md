## Authorization-Controlled Vault System

This project implements a secure Ethereum vault in which withdrawals are permitted only when they are approved by a trusted off-chain signer. Each approval (authorization) is valid for a single use and cannot be reused.

### System Architecture

The system consists of two main smart contracts:

AuthorizationManager
- Validates cryptographic (ECDSA) signatures
- Tracks used authorizations to prevent replay attacks

SecureVault
- Stores ETH securely
- Allows fund withdrawals only after successful authorization verification

## Local Setup and Deployment

The project is deployed locally using Docker and Hardhat.

### Running the system

docker compose build --no-cache
docker compose up

This process will:
- Start a local Hardhat blockchain instance
- Deploy the AuthorizationManager contract
- Deploy the SecureVault contract
- Output the deployed contract addresses to the console

## Authorization Workflow

### Step 1: Off-chain Authorization Generation

A trusted signer generates an authorization by signing the hash of the following data:

keccak256(
  abi.encode(
    vaultAddress,
    chainId,
    recipient,
    amount,
    nonce
  )
)

This hash is signed using the signer’s private key with the ECDSA algorithm.

### Step 2: On-chain Withdrawal Request

Any user can submit a withdrawal request by calling the withdraw() function on the SecureVault contract:

withdraw(
  recipient,
  amount,
  nonce,
  signature
)

### Step 3: Verification and Authorization Consumption

During the withdrawal execution:

1. SecureVault forwards the request to AuthorizationManager.
2. AuthorizationManager:
   - Recomputes the authorization hash
   - Recovers the signer’s address from the signature
   - Verifies that the signer matches the trusted signer
   - Confirms that the authorization has not already been used
   - Marks the authorization as consumed

### Step 4: Transfer Execution

Once verification succeeds:
- ETH is transferred to the recipient
- The authorization becomes invalid for any future use

## Tested Failure Cases

Reused Authorization
- Attempting to reuse the same signature
- Rejected due to prior consumption

## Invalid Signature
- Signature not produced by the trusted signer
- Rejected during verification

## Insufficient Funds
- Withdrawal amount exceeds the vault balance
- Transaction is reverted

## Security Guarantees

- Replay attack protection
- Off-chain authorization with on-chain enforcement
- No privileged withdrawal access
- Deterministic deployment
