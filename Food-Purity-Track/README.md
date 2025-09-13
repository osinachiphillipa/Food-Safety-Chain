# Decentralized Food Safety & Certification Registry Smart Contract

## Overview

The Decentralized Food Safety & Certification Registry is a blockchain-based system built on the Stacks blockchain that provides tamper-proof food product registration, certification management, supply chain tracking, and inspector authorization. This smart contract ensures transparency and trust in the food safety ecosystem through immutable record-keeping and decentralized verification.

## Features

### Core Functionality
- **Food Product Registration**: Register food products with comprehensive tracking information
- **Certification Management**: Issue, renew, and revoke food safety certifications
- **Inspector Authorization**: Manage authorized inspectors for different certification types
- **Supply Chain Tracking**: Record and track food products through the supply chain
- **Audit Trail**: Maintain complete certification history and actions

### Supported Certifications
1. Organic Certification
2. Halal Certification
3. Kosher Certification
4. Non-GMO Certification
5. Fair Trade Certification
6. Gluten-Free Certification
7. Vegan Certification

## Contract Architecture

### Data Structures

#### Food Product Registry
Stores comprehensive product information including:
- Producer information
- Product details and category
- Manufacturing data
- Batch identification
- Registration timestamp

#### Certification Records
Maintains certification data including:
- Certifying inspector
- Issue and expiration dates
- Document hash for verification
- Validity status
- Inspection notes

#### Inspector Authorization Registry
Tracks authorized inspectors with:
- Authorization details
- Certification type permissions
- Authorization status
- Inspector information

#### Supply Chain Event Log
Records supply chain events with:
- Event descriptions and locations
- Timestamps and handlers
- Environmental data (temperature, humidity)
- Detailed notes

### Error Codes

| Code | Error | Description |
|------|-------|-------------|
| 1001 | ERR-UNAUTHORIZED-ACCESS | Unauthorized access attempt |
| 1002 | ERR-FOOD-PRODUCT-NOT-FOUND | Product not found in registry |
| 1003 | ERR-CERTIFICATE-NOT-FOUND | Certificate not found |
| 1004 | ERR-INVALID-CERTIFICATE-TYPE | Invalid certification type |
| 1005 | ERR-FOOD-PRODUCT-ALREADY-EXISTS | Product already registered |
| 1006 | ERR-CERTIFICATE-EXPIRED | Certificate has expired |
| 1007 | ERR-INSPECTOR-NOT-AUTHORIZED | Inspector not authorized |
| 1008 | ERR-INVALID-INPUT-PARAMETERS | Invalid input parameters |
| 1009 | ERR-CERTIFICATE-ALREADY-EXISTS | Certificate already exists |
| 1010 | ERR-SUPPLY-CHAIN-ENTRY-NOT-FOUND | Supply chain entry not found |

## Public Functions

### Product Management

#### register-new-food-product
Register a new food product in the system.

**Parameters:**
- `product-identifier` (string-ascii 64): Unique product identifier
- `product-display-name` (string-utf8 256): Product display name
- `food-category` (string-ascii 32): Food category
- `production-location` (string-utf8 128): Production location
- `manufacturing-date` (uint): Manufacturing date
- `batch-identifier` (string-ascii 32): Batch identifier

**Returns:** `(response (string-ascii 64) uint)`

#### update-food-product-status
Update the operational status of a food product.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `new-operational-status` (bool): New status

**Returns:** `(response bool uint)`

#### transfer-food-product-ownership
Transfer ownership of a food product to another entity.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `new-food-producer` (principal): New producer address

**Returns:** `(response bool uint)`

### Certification Management

#### issue-food-safety-certificate
Issue a new food safety certificate for a product.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `certificate-type` (uint): Certification type (1-7)
- `certificate-expiration-date` (uint): Expiration block height
- `certificate-document-hash` (buff 32): Document hash
- `inspection-detailed-notes` (string-utf8 512): Inspection notes

**Returns:** `(response bool uint)`

#### renew-food-safety-certificate
Renew an existing food safety certificate.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `certificate-type` (uint): Certification type
- `new-certificate-expiration-date` (uint): New expiration date
- `new-certificate-document-hash` (buff 32): New document hash
- `inspection-detailed-notes` (string-utf8 512): Inspection notes

**Returns:** `(response bool uint)`

#### revoke-food-safety-certificate
Revoke a food safety certificate.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `certificate-type` (uint): Certification type
- `revocation-reason` (string-utf8 256): Reason for revocation

**Returns:** `(response bool uint)`

### Inspector Management

#### authorize-food-safety-inspector
Authorize an inspector for specific certification types (Admin only).

**Parameters:**
- `inspector-address` (principal): Inspector's address
- `certificate-type` (uint): Certification type
- `inspector-display-name` (string-utf8 128): Inspector name

**Returns:** `(response bool uint)`

#### revoke-inspector-authorization
Revoke inspector authorization (Admin only).

**Parameters:**
- `inspector-address` (principal): Inspector's address
- `certificate-type` (uint): Certification type

**Returns:** `(response bool uint)`

### Supply Chain Tracking

#### add-supply-chain-tracking-event
Add a new supply chain event for a product.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `event-type-description` (string-ascii 32): Event type
- `event-geographic-location` (string-utf8 128): Event location
- `event-descriptive-notes` (string-utf8 256): Event notes
- `recorded-temperature-celsius` (optional int): Temperature reading
- `recorded-humidity-percentage` (optional uint): Humidity reading

**Returns:** `(response uint uint)`

### Batch Verification

#### batch-verify-organic-certifications
Verify organic certifications for multiple products.

**Parameters:**
- `product-identifiers` (list 10 (string-ascii 64)): List of product IDs

**Returns:** `(response (list 10 {product-identifier: (string-ascii 64), has-valid-certification: bool}) uint)`

#### batch-verify-halal-certifications
Verify halal certifications for multiple products.

**Parameters:**
- `product-identifiers` (list 10 (string-ascii 64)): List of product IDs

**Returns:** `(response (list 10 {product-identifier: (string-ascii 64), has-valid-certification: bool}) uint)`

#### batch-verify-kosher-certifications
Verify kosher certifications for multiple products.

**Parameters:**
- `product-identifiers` (list 10 (string-ascii 64)): List of product IDs

**Returns:** `(response (list 10 {product-identifier: (string-ascii 64), has-valid-certification: bool}) uint)`

## Read-Only Functions

### Product Information

#### get-food-product-details
Retrieve complete food product information.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier

**Returns:** Product details or none

#### check-product-existence
Check if a product exists in the registry.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier

**Returns:** `bool`

### Certification Verification

#### get-active-certification-status
Get valid certification status with expiration check.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `certificate-type` (uint): Certification type

**Returns:** Certificate data or none

#### get-all-product-certifications
Retrieve all certifications for a specific product.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier

**Returns:** Object with all certification statuses

#### check-certification-expiration-status
Check if a certification has expired.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `certificate-type` (uint): Certification type

**Returns:** `bool`

### Inspector Verification

#### check-inspector-authorization-status
Verify inspector authorization status.

**Parameters:**
- `inspector-address` (principal): Inspector's address
- `certificate-type` (uint): Certification type

**Returns:** `bool`

### Supply Chain Information

#### get-supply-chain-event-details
Get supply chain event details.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `event-sequence-id` (uint): Event ID

**Returns:** Event details or none

#### get-certification-history-entry
Retrieve certification history entry.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `history-sequence-id` (uint): History ID

**Returns:** History entry or none

### Contract Statistics

#### get-contract-operational-statistics
Get comprehensive contract statistics.

**Returns:** Object with operational statistics

#### validate-product-data-integrity
Validate product data integrity and completeness.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier

**Returns:** Integrity validation results

## Emergency Functions (Admin Only)

### emergency-suspend-contract-operations
Suspend contract operations for security issues.

**Returns:** `(response bool uint)`

### resume-contract-operations
Resume normal contract operations.

**Returns:** `(response bool uint)`

### emergency-revoke-food-safety-certificate
Emergency revocation of certificates for safety violations.

**Parameters:**
- `product-identifier` (string-ascii 64): Product identifier
- `certificate-type` (uint): Certification type
- `emergency-revocation-reason` (string-utf8 256): Revocation reason

**Returns:** `(response bool uint)`

## Deployment and Usage

### Prerequisites
- Stacks blockchain node access
- Clarity smart contract deployment tools
- Valid Stacks address for contract deployment

### Deployment Steps
1. Deploy the contract to the Stacks blockchain
2. Initialize the contract using `initialize-food-certification-contract`
3. Authorize initial inspectors using `authorize-food-safety-inspector`
4. Begin registering food products

### Usage Examples

#### Registering a Food Product
```clarity
(contract-call? .food-safety-registry register-new-food-product
    "PROD-123-ABC"
    u"Organic Tomatoes"
    "VEGETABLES"
    u"California Farm Co."
    u1000000
    "BATCH-2024-001")
```

#### Issuing a Certificate
```clarity
(contract-call? .food-safety-registry issue-food-safety-certificate
    "PROD-123-ABC"
    u1  ;; organic certification
    u2000000  ;; expiration block
    0x1234567890abcdef1234567890abcdef12345678  ;; document hash
    u"Product meets organic standards")
```

#### Verifying Certification
```clarity
(contract-call? .food-safety-registry get-active-certification-status
    "PROD-123-ABC"
    u1)  ;; organic certification
```

## Security Considerations

### Access Control
- Contract administrator has emergency powers
- Inspectors can only act within their authorized certification types
- Product owners can manage their own products

### Data Validation
- Comprehensive input validation for all functions
- Hash verification for certificate documents
- Temperature and humidity range validation

### Audit Trail
- Complete history of all certification actions
- Immutable supply chain event logging
- Tamper-proof record keeping

## Integration Guidelines

### Frontend Integration
- Use read-only functions for displaying product information
- Implement proper error handling for all contract calls
- Cache frequently accessed data for performance

### API Development
- Create RESTful endpoints for common queries
- Implement batch operations for efficiency
- Add proper authentication and rate limiting

### Mobile Applications
- Implement QR code scanning for product identification
- Provide offline verification capabilities
- Enable push notifications for certification updates