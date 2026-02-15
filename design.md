# Design Document: BharatDrive Document Vault

## Overview

BharatDrive is a privacy-first decentralized document vault that combines blockchain technology, decentralized storage, AI-powered metadata generation, and cryptographic encryption. The system architecture ensures that users maintain complete ownership and control of their documents while benefiting from intelligent document understanding and tamper-proof verification.

The system follows a multi-layered architecture:
1. **Frontend Layer**: Web3-enabled user interface for document management
2. **Processing Layer**: Document text extraction and AI metadata generation
3. **Encryption Layer**: Lit Protocol for access-controlled encryption
4. **Storage Layer**: IPFS for decentralized content storage
5. **Blockchain Layer**: Smart contract for ownership records and access control

Key design principles:
- **Privacy-first**: No plaintext documents stored publicly
- **Decentralization**: No single point of failure or control
- **Cryptographic ownership**: Wallet-based authentication and authorization
- **Verifiability**: Hash-based integrity checking
- **Intelligent organization**: AI-powered metadata for document discovery

## Architecture

### System Components

```mermaid
graph TB
    User[User with Web3 Wallet]
    Frontend[Frontend DApp]
    TextExtractor[Text Extraction Service]
    Bedrock[Amazon Bedrock AI]
    LitProtocol[Lit Protocol]
    IPFS[IPFS Network]
    Blockchain[Smart Contract on Blockchain]
    
    User -->|Upload Document| Frontend
    Frontend -->|Extract Text| TextExtractor
    TextExtractor -->|Send Text| Bedrock
    Bedrock -->|Return Metadata| Frontend
    Frontend -->|Encrypt Document| LitProtocol
    Frontend -->|Upload Encrypted Doc| IPFS
    Frontend -->|Upload Metadata| IPFS
    IPFS -->|Return CIDs| Frontend
    Frontend -->|Store Ownership Record| Blockchain
    Blockchain -->|Emit Event| Frontend
    
    User -->|View Documents| Frontend
    Frontend -->|Query Ownership| Blockchain
    Blockchain -->|Return CIDs| Frontend
    Frontend -->|Retrieve Content| IPFS
    Frontend -->|Decrypt| LitProtocol
    LitProtocol -->|Return Plaintext| Frontend
```

### Data Flow

**Upload Flow:**
1. User selects document and initiates upload
2. Frontend extracts text from document (PDF/image OCR)
3. Extracted text sent to Amazon Bedrock for AI analysis
4. Bedrock returns structured metadata (type, summary, keywords, extracted data)
5. Original document encrypted using Lit Protocol with wallet-based access control
6. Encrypted document uploaded to IPFS → receives encrypted_doc_CID
7. Metadata JSON uploaded to IPFS → receives metadata_CID
8. Document hash computed from original document
9. Smart contract called with: encrypted_doc_CID, metadata_CID, document_hash, timestamp
10. Smart contract emits DocumentUploaded event
11. User receives confirmation

**Retrieval Flow:**
1. User connects wallet and accesses dashboard
2. Frontend queries smart contract for documents owned by user's address
3. Smart contract returns array of document records (CIDs, hashes, timestamps)
4. Frontend displays document list with metadata
5. User selects document to view
6. Frontend retrieves encrypted document from IPFS using encrypted_doc_CID
7. Frontend retrieves metadata from IPFS using metadata_CID
8. User initiates decryption
9. Lit Protocol verifies wallet ownership and decrypts document
10. Frontend computes hash of decrypted document
11. Hash compared with stored document_hash for integrity verification
12. Decrypted document displayed to user

### Technology Stack

- **Frontend**: React/Next.js with Web3 integration (ethers.js or web3.js)
- **Wallet Connection**: WalletConnect or MetaMask
- **Text Extraction**: PDF.js for PDFs, Tesseract.js for OCR on images
- **AI Service**: Amazon Bedrock (Claude or Titan models)
- **Encryption**: Lit Protocol SDK
- **Storage**: IPFS (via Pinata, Infura, or local node)
- **Blockchain**: Ethereum-compatible chain (testnet for demo)
- **Smart Contract**: Solidity
- **Hashing**: SHA-256 for document integrity

## Components and Interfaces

### Frontend Components

**DocumentUploadComponent**
- Handles file selection and validation
- Triggers text extraction
- Manages upload workflow state
- Displays progress feedback

**MetadataGeneratorComponent**
- Interfaces with Bedrock API
- Formats AI responses into structured JSON
- Handles API errors and retries

**EncryptionComponent**
- Integrates Lit Protocol SDK
- Manages encryption with access control conditions
- Handles decryption requests with wallet verification

**IPFSStorageComponent**
- Uploads encrypted documents to IPFS
- Uploads metadata to IPFS
- Retrieves content by CID
- Handles IPFS network errors and timeouts

**BlockchainComponent**
- Connects to smart contract
- Sends transactions for document storage
- Queries ownership records
- Listens for events

**DashboardComponent**
- Displays user's document list
- Shows metadata and verification status
- Handles document retrieval and decryption
- Performs integrity verification

### Smart Contract Interface

```solidity
// Simplified interface
contract DocumentVault {
    struct DocumentRecord {
        string encryptedDocCID;
        string metadataCID;
        bytes32 documentHash;
        address owner;
        uint256 timestamp;
    }
    
    // Store a new document record
    function storeDocument(
        string memory _encryptedDocCID,
        string memory _metadataCID,
        bytes32 _documentHash
    ) external returns (uint256 documentId);
    
    // Get documents owned by caller
    function getMyDocuments() external view returns (DocumentRecord[] memory);
    
    // Get specific document by ID (only if caller is owner)
    function getDocument(uint256 _documentId) external view returns (DocumentRecord memory);
    
    // Verify document ownership
    function isOwner(uint256 _documentId, address _address) external view returns (bool);
    
    // Event emitted on document upload
    event DocumentUploaded(
        uint256 indexed documentId,
        address indexed owner,
        string encryptedDocCID,
        string metadataCID,
        uint256 timestamp
    );
}
```

### External Service Interfaces

**Amazon Bedrock API**
```typescript
interface BedrockRequest {
    prompt: string;  // Extracted text with instructions
    maxTokens: number;
    temperature: number;
}

interface BedrockResponse {
    documentType: string;
    summary: string;  // Max 100 words
    keywords: string[];
    extractedData: {
        [key: string]: string;  // Dynamic fields (names, dates, IDs, etc.)
    };
}
```

**Lit Protocol Interface**
```typescript
interface LitEncryptionParams {
    content: Uint8Array;  // Document bytes
    accessControlConditions: {
        contractAddress: string;
        standardContractType: string;
        chain: string;
        method: string;
        parameters: string[];
        returnValueTest: {
            comparator: string;
            value: string;
        };
    }[];
}

interface LitDecryptionParams {
    encryptedContent: Blob;
    encryptedSymmetricKey: string;
    accessControlConditions: any[];
    chain: string;
}
```

**IPFS Interface**
```typescript
interface IPFSUploadResponse {
    cid: string;  // Content Identifier
    size: number;
}

interface IPFSRetrieveParams {
    cid: string;
}
```

## Data Models

### Document Record (On-Chain)

```typescript
interface DocumentRecord {
    documentId: number;           // Unique identifier
    encryptedDocCID: string;      // IPFS CID for encrypted document
    metadataCID: string;          // IPFS CID for metadata
    documentHash: string;         // SHA-256 hash of original document
    owner: string;                // Wallet address
    timestamp: number;            // Unix timestamp
}
```

### Metadata (Off-Chain, stored on IPFS)

```typescript
interface DocumentMetadata {
    documentType: string;         // e.g., "Aadhaar Card", "Degree Certificate"
    summary: string;              // AI-generated summary (max 100 words)
    keywords: string[];           // Relevant keywords
    extractedData: {              // Dynamic fields
        [key: string]: string;
    };
    originalFileName: string;
    fileSize: number;
    mimeType: string;
    uploadDate: string;           // ISO 8601 format
}
```

### Application State

```typescript
interface AppState {
    wallet: {
        address: string | null;
        connected: boolean;
        chainId: number | null;
    };
    documents: DocumentRecord[];
    currentDocument: {
        file: File | null;
        extractedText: string | null;
        metadata: DocumentMetadata | null;
        encryptedContent: Blob | null;
        uploadProgress: number;
        status: 'idle' | 'extracting' | 'generating_metadata' | 'encrypting' | 'uploading' | 'storing' | 'complete' | 'error';
        error: string | null;
    };
}
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Document Upload and Validation Properties

**Property 1: File Type Validation**
*For any* file submitted for upload, the system should accept the file if and only if it is a PDF, JPEG, PNG, or certificate file format.
**Validates: Requirements 1.1**

**Property 2: Text Extraction Completeness**
*For any* document containing text, the text extraction process should return non-empty extracted text content.
**Validates: Requirements 1.2**

**Property 3: Upload Failure State Consistency**
*For any* system state, if a document upload fails, the system state should remain unchanged from before the upload attempt.
**Validates: Requirements 1.3**

**Property 4: File Size Validation**
*For any* file, the system should accept it for processing if and only if its size is within the configured acceptable limits.
**Validates: Requirements 1.5**

### AI Metadata Generation Properties

**Property 5: Bedrock API Integration**
*For any* extracted text, when metadata generation is triggered, the system should invoke the Bedrock API with the extracted text as input.
**Validates: Requirements 2.1**

**Property 6: Metadata Structure Completeness**
*For any* Bedrock response, the generated metadata should contain all required fields: documentType, summary, keywords array, and extractedData object.
**Validates: Requirements 2.2, 2.4, 2.5**

**Property 7: Summary Word Count Constraint**
*For any* generated summary, the word count should be less than or equal to 100 words.
**Validates: Requirements 2.3**

**Property 8: Metadata JSON Round-Trip**
*For any* generated metadata object, serializing to JSON and then parsing should produce an equivalent metadata structure.
**Validates: Requirements 2.6**

**Property 9: Bedrock Response Time**
*For any* Bedrock API call, the response should be received within 10 seconds or a timeout error should be returned.
**Validates: Requirements 2.7**

**Property 10: Bedrock Error Recovery**
*For any* Bedrock API failure, the system should return an error message and maintain a state that allows retry without data loss.
**Validates: Requirements 2.8**

### Encryption Properties

**Property 11: Encryption Before Storage**
*For any* document ready for storage, encryption should complete successfully before any IPFS upload operation is initiated.
**Validates: Requirements 3.1**

**Property 12: Owner-Only Decryption**
*For any* encrypted document and any wallet address, decryption should succeed if and only if the wallet address matches the owner address.
**Validates: Requirements 3.2, 6.9, 7.3**

**Property 13: Encryption Prevents Plaintext Reading**
*For any* document, after encryption, the encrypted content should not contain readable plaintext without decryption.
**Validates: Requirements 3.3**

**Property 14: Encryption Failure Prevents Storage**
*For any* document, if encryption fails, no IPFS upload or blockchain storage operation should be executed.
**Validates: Requirements 3.4**

**Property 15: IPFS Plaintext Exclusion**
*For any* content uploaded to IPFS, the content should be encrypted and not contain plaintext document data.
**Validates: Requirements 3.5, 7.1**

**Property 16: Encryption-Decryption Round-Trip**
*For any* document, encrypting with an owner address and then decrypting with the same owner address should produce the original document content.
**Validates: Requirements 6.5**

### Decentralized Storage Properties

**Property 17: IPFS Upload Returns CID**
*For any* encrypted document uploaded to IPFS, the upload operation should return a valid CID string.
**Validates: Requirements 4.2**

**Property 18: Metadata IPFS Upload Returns CID**
*For any* metadata JSON uploaded to IPFS, the upload operation should return a valid CID string.
**Validates: Requirements 4.4**

**Property 19: Separate CIDs for Document and Metadata**
*For any* document upload, the CID for the encrypted document and the CID for the metadata should be different values.
**Validates: Requirements 4.5**

**Property 20: IPFS Failure Recovery**
*For any* IPFS upload failure, the system should return an error and maintain a state that allows retry.
**Validates: Requirements 4.6**

**Property 21: IPFS Retrieval by CID**
*For any* valid CID stored in the system, retrieving content from IPFS using that CID should return the content that was originally uploaded with that CID.
**Validates: Requirements 6.3**

### Blockchain Storage Properties

**Property 22: Complete Document Record Storage**
*For any* successful document upload, the smart contract should store a record containing all required fields: encrypted file CID, metadata CID, document hash, owner address, and timestamp.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

**Property 23: Document Upload Event Emission**
*For any* successful document storage transaction, the smart contract should emit a DocumentUploaded event with the document ID, owner address, CIDs, and timestamp.
**Validates: Requirements 5.6**

**Property 24: Owner-Only Document Query**
*For any* user querying their documents, the smart contract should return only documents where the owner address matches the caller's address.
**Validates: Requirements 5.7**

**Property 25: Unauthorized Access Prevention**
*For any* document and any wallet address, if the wallet address is not the owner, attempts to retrieve the document data should be rejected.
**Validates: Requirements 5.8**

**Property 26: Gas Efficiency Threshold**
*For any* document storage or retrieval operation, the gas used should be below the defined efficiency threshold for the operation type.
**Validates: Requirements 5.9, 8.3**

### Dashboard and Retrieval Properties

**Property 27: Dashboard Document Ownership Filter**
*For any* connected wallet, the dashboard should display exactly the set of documents where the owner address matches the wallet address.
**Validates: Requirements 6.1**

**Property 28: Document Display Completeness**
*For any* document displayed in the dashboard, the rendered entry should include document type, summary, upload date, and verification status.
**Validates: Requirements 6.2**

**Property 29: Document Hash Integrity Verification**
*For any* retrieved document, computing the hash of the document and comparing it to the stored hash should correctly identify whether the document has been modified.
**Validates: Requirements 6.6**

**Property 30: Hash Match Verification Status**
*For any* document where the computed hash matches the stored hash, the system should indicate the document is verified and unmodified.
**Validates: Requirements 6.7**

**Property 31: Hash Mismatch Warning**
*For any* document where the computed hash does not match the stored hash, the system should display a warning about potential tampering.
**Validates: Requirements 6.8, 9.5**

### Privacy and Security Properties

**Property 32: Blockchain Plaintext Exclusion**
*For any* data stored on the blockchain, the data should not contain plaintext document content.
**Validates: Requirements 7.2**

**Property 33: Wallet Disconnection Memory Clearing**
*For any* wallet disconnection event, all decrypted document data should be cleared from application memory.
**Validates: Requirements 7.6**

### Performance Properties

**Property 34: Upload Progress Feedback**
*For any* document upload operation, the system should update progress state at each major step (extracting, generating metadata, encrypting, uploading, storing).
**Validates: Requirements 8.2**

**Property 35: IPFS Timeout Handling**
*For any* IPFS operation, if the operation exceeds the configured timeout duration, the system should return a timeout error.
**Validates: Requirements 8.5**

### Error Handling Properties

**Property 36: Descriptive Error Messages**
*For any* operation failure, the system should return an error message that describes the failure reason.
**Validates: Requirements 9.1**

**Property 37: Error State Consistency**
*For any* operation that fails, the system should not create partial records or leave the system in an inconsistent state.
**Validates: Requirements 9.2**

**Property 38: Network Timeout User Feedback**
*For any* network operation timeout, the system should inform the user and provide an option to retry the operation.
**Validates: Requirements 9.3**

**Property 39: Wallet Connection Loss Handling**
*For any* wallet connection loss event, the system should prompt the user to reconnect their wallet.
**Validates: Requirements 9.4**

## Error Handling

### Error Categories

**1. User Input Errors**
- Invalid file type
- File size exceeds limit
- Empty or corrupted file
- Response: Clear error message, allow user to select different file

**2. Text Extraction Errors**
- PDF parsing failure
- OCR failure on image
- Unsupported file format
- Response: Descriptive error, suggest alternative format or manual entry

**3. AI Service Errors**
- Bedrock API timeout (>10 seconds)
- Bedrock API rate limit
- Bedrock API authentication failure
- Invalid response format
- Response: Error message with retry option, fallback to manual metadata entry

**4. Encryption Errors**
- Lit Protocol initialization failure
- Encryption operation failure
- Access control condition setup failure
- Response: Error message, prevent upload, allow retry

**5. IPFS Errors**
- Upload timeout
- Network connectivity issues
- IPFS node unavailable
- CID retrieval failure
- Response: Error message with retry option, check network status

**6. Blockchain Errors**
- Transaction rejection
- Insufficient gas
- Network congestion
- Smart contract revert
- Wallet disconnection during transaction
- Response: Descriptive error, suggest gas adjustment, allow retry

**7. Decryption Errors**
- Unauthorized wallet attempting decryption
- Lit Protocol decryption failure
- Corrupted encrypted content
- Response: Clear access denied message or decryption failure notice

**8. Integrity Verification Errors**
- Hash mismatch (document tampered)
- Missing hash in blockchain record
- Response: Clear warning about potential tampering, prevent document use

### Error Recovery Strategies

**Retry with Exponential Backoff**
- Applied to: Bedrock API calls, IPFS uploads, blockchain transactions
- Max retries: 3
- Backoff: 1s, 2s, 4s

**State Rollback**
- If any step in upload pipeline fails, rollback to previous stable state
- No partial records created
- User can restart upload from beginning

**Graceful Degradation**
- If AI metadata generation fails, allow manual metadata entry
- If IPFS is slow, show progress indicator and allow cancellation
- If blockchain is congested, queue transaction and notify user

**User Notification**
- All errors displayed with clear, non-technical language
- Provide actionable next steps
- Log technical details for debugging (without sensitive data)

## Testing Strategy

### Dual Testing Approach

The system will employ both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
- Specific document types (Aadhaar, PAN, degree certificate)
- Edge cases (empty files, maximum file size, special characters)
- Error conditions (network failures, invalid inputs)
- Integration points between components

**Property Tests**: Verify universal properties across all inputs
- Run minimum 100 iterations per property test
- Use randomized inputs to cover wide range of scenarios
- Each property test references its design document property
- Tag format: **Feature: bharatdrive-document-vault, Property {number}: {property_text}**

### Property-Based Testing Configuration

**Testing Library**: 
- For JavaScript/TypeScript: fast-check
- For Solidity: Foundry with property-based testing

**Test Configuration**:
- Minimum 100 runs per property test
- Seed-based randomization for reproducibility
- Shrinking enabled to find minimal failing cases

**Property Test Structure**:
```typescript
// Example property test
test('Property 16: Encryption-Decryption Round-Trip', async () => {
  // Feature: bharatdrive-document-vault, Property 16: Encryption-Decryption Round-Trip
  await fc.assert(
    fc.asyncProperty(
      fc.uint8Array({ minLength: 1, maxLength: 10000 }), // Random document content
      fc.string(), // Random owner address
      async (documentContent, ownerAddress) => {
        const encrypted = await encryptDocument(documentContent, ownerAddress);
        const decrypted = await decryptDocument(encrypted, ownerAddress);
        expect(decrypted).toEqual(documentContent);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Coverage Areas

**Frontend Components**
- Document upload flow
- Metadata display
- Encryption/decryption UI
- Dashboard rendering
- Error message display

**Smart Contract**
- Document storage
- Ownership verification
- Access control
- Event emission
- Gas optimization

**Integration Tests**
- End-to-end upload flow
- End-to-end retrieval flow
- Wallet connection and disconnection
- Error recovery scenarios

**Security Tests**
- Unauthorized access attempts
- Encryption strength
- Plaintext leakage prevention
- Hash integrity verification

### Testing Priorities

1. **Critical Path**: Upload and retrieval flows must work correctly
2. **Security**: Encryption, access control, and privacy properties
3. **Data Integrity**: Hash verification and round-trip properties
4. **Error Handling**: All error scenarios handled gracefully
5. **Performance**: Response times within acceptable limits

### Test Data

**Document Generators**:
- Random PDFs with varying text content
- Random images with OCR-able text
- Various file sizes (small, medium, large, at limit)
- Different document types (certificates, IDs, forms)

**Wallet Generators**:
- Valid Ethereum addresses
- Multiple distinct addresses for access control testing

**Metadata Generators**:
- Random document types
- Random summaries (varying word counts)
- Random keyword arrays
- Random extracted data objects

### Continuous Testing

- Run property tests on every commit
- Run full integration tests before deployment
- Monitor gas costs in smart contract tests
- Track test execution time and optimize slow tests
