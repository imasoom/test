# Blockchain Smart Contracts

Solidity smart contracts for a decentralized medical records management system.

## Overview

This directory contains 4 Solidity smart contracts that form the blockchain layer of the medical records management system. These contracts enable decentralized storage, access control, and patient-doctor interactions.

## Smart Contracts

### 1. MedicalRecords.sol

**Purpose**: Store and manage medical record metadata on the blockchain.

**Key Features**:
- Create medical records with IPFS hash references
- Update record metadata
- Change record status (Private/Shared)
- Soft delete records
- Track record ownership
- Query records by patient

**Main Functions**:
```solidity
createRecord(name, type, ipfsHash) → recordId
updateRecord(recordId, newIpfsHash)
changeRecordStatus(recordId, newStatus)
deleteRecord(recordId)
getRecord(recordId) → record details
getPatientRecords(patientAddress) → record IDs
```

**Events**:
- `RecordCreated` - New record added
- `RecordUpdated` - Record modified
- `RecordStatusChanged` - Privacy status changed
- `RecordDeleted` - Record deactivated

---

### 2. AccessControl.sol

**Purpose**: Manage doctor access permissions to patient medical records.

**Key Features**:
- Grant time-limited access to doctors
- Specify which records are accessible
- Set access levels (Read, Write, Admin)
- Revoke access anytime
- Check access validity
- Automatic expiry handling

**Main Functions**:
```solidity
grantAccess(doctor, name, hospital, specialty, duration, level, recordIds) → grantId
revokeAccess(grantId)
changeAccessLevel(grantId, newLevel)
checkAccess(doctorAddress, recordId) → bool
getGrant(grantId) → grant details
checkAndExpireGrant(grantId)
```

**Access Levels**:
- `Read` - View records only
- `Write` - View and update records
- `Admin` - Full control including deletion

**Events**:
- `AccessGranted` - Doctor granted access
- `AccessRevoked` - Access removed
- `AccessLevelChanged` - Permission level updated
- `AccessExpired` - Grant expired

---

### 3. AccessRequest.sol

**Purpose**: Handle access request workflow between doctors and patients.

**Key Features**:
- Doctors request access to specific records
- Patients approve or reject requests
- Request expiry (30 days default)
- Request cancellation
- Reason tracking
- Response messages

**Main Functions**:
```solidity
createRequest(patient, doctorName, specialty, hospital, reason, recordIds) → requestId
approveRequest(requestId, response)
rejectRequest(requestId, response)
cancelRequest(requestId)
checkAndExpireRequest(requestId)
getRequest(requestId) → request details
getPendingRequestsForPatient(patient) → request IDs
```

**Request Statuses**:
- `Pending` - Awaiting patient response
- `Approved` - Patient approved
- `Rejected` - Patient rejected or doctor cancelled
- `Expired` - Request timed out (30 days)

**Events**:
- `RequestCreated` - New access request
- `RequestApproved` - Patient approved
- `RequestRejected` - Patient rejected
- `RequestExpired` - Request timed out
- `RequestCancelled` - Doctor cancelled

---

### 4. PatientRegistry.sol

**Purpose**: Register and verify patients and doctors in the system.

**Key Features**:
- Patient registration with medical info
- Doctor registration with credentials
- Doctor verification by admin
- Emergency contact management
- Profile updates
- Account deactivation
- Statistics tracking

**Main Functions**:
```solidity
// Patient Functions
registerPatient(name, dateOfBirth, bloodType, allergies, emergencyContact)
updatePatientInfo(bloodType, allergies, emergencyContact)
setEmergencyContact(name, relationship, phone, address)
deactivatePatient()

// Doctor Functions
registerDoctor(name, specialty, hospital, licenseNumber)
verifyDoctor(doctorAddress) // Admin only
unverifyDoctor(doctorAddress) // Admin only
deactivateDoctor()

// Query Functions
getPatient(address) → patient details
getDoctor(address) → doctor details
isPatient(address) → bool
isVerifiedDoctor(address) → bool
getStatistics() → counts
```

**Events**:
- `PatientRegistered` - New patient joined
- `PatientUpdated` - Profile updated
- `DoctorRegistered` - New doctor joined
- `DoctorVerified` - Doctor verified
- `DoctorUnverified` - Verification removed
- `EmergencyContactUpdated` - Contact info changed
- `PatientDeactivated` - Account deactivated
- `DoctorDeactivated` - Account deactivated

---

## Architecture

```
┌─────────────────────┐
│  PatientRegistry    │  ← Manages user identities
└─────────────────────┘
          │
          ├─────────────────────────────────┐
          │                                 │
┌─────────────────────┐         ┌─────────────────────┐
│  MedicalRecords     │         │  AccessRequest      │
│                     │         │                     │
│  - Stores metadata  │         │  - Request workflow │
│  - IPFS references  │         │  - Approval flow    │
└─────────────────────┘         └─────────────────────┘
          │                                 │
          └────────────┬────────────────────┘
                       │
              ┌─────────────────────┐
              │  AccessControl      │
              │                     │
              │  - Grant access     │
              │  - Check permissions│
              │  - Revoke access    │
              └─────────────────────┘
```

## Data Flow Example

### Creating a Medical Record
1. Patient calls `PatientRegistry.registerPatient()` to register
2. Patient uploads medical file to IPFS
3. Patient calls `MedicalRecords.createRecord()` with IPFS hash
4. Record stored on blockchain with metadata
5. `RecordCreated` event emitted

### Doctor Requesting Access
1. Doctor calls `PatientRegistry.registerDoctor()` to register
2. Admin calls `PatientRegistry.verifyDoctor()` to verify credentials
3. Doctor calls `AccessRequest.createRequest()` for specific records
4. Patient receives `RequestCreated` event
5. Patient calls `AccessRequest.approveRequest()`
6. Patient calls `AccessControl.grantAccess()` to actually grant permission
7. Doctor can now access records via `AccessControl.checkAccess()`

## Security Features

### Access Control
- ✅ Only record owners can modify their records
- ✅ Only patients can grant/revoke access
- ✅ Only verified doctors can request access
- ✅ Time-limited access grants with expiry
- ✅ Granular permissions (Read/Write/Admin)

### Data Privacy
- ✅ Medical data stored off-chain (IPFS)
- ✅ Only metadata/hashes on blockchain
- ✅ Private by default
- ✅ Explicit sharing required

### Verification
- ✅ Admin-verified doctors only
- ✅ License number validation
- ✅ Hospital affiliation tracking
- ✅ Account deactivation capability

## Deployment

### Prerequisites
- Solidity ^0.8.0
- Ethereum development environment (Hardhat/Truffle)
- Node.js for deployment scripts
- Test network or mainnet access

### Deployment Order
1. **PatientRegistry** - Deploy first (foundation)
2. **MedicalRecords** - Deploy second (core functionality)
3. **AccessControl** - Deploy third (permissions)
4. **AccessRequest** - Deploy fourth (workflow)

### Example Deployment (Hardhat)
```javascript
// deploy.js
const PatientRegistry = await ethers.getContractFactory("PatientRegistry");
const registry = await PatientRegistry.deploy();

const MedicalRecords = await ethers.getContractFactory("MedicalRecords");
const records = await MedicalRecords.deploy();

const AccessControl = await ethers.getContractFactory("AccessControl");
const access = await AccessControl.deploy();

const AccessRequest = await ethers.getContractFactory("AccessRequest");
const requests = await AccessRequest.deploy();
```

## Gas Optimization

### Estimated Gas Costs (approximate)
- Register Patient: ~200,000 gas
- Register Doctor: ~180,000 gas
- Create Record: ~150,000 gas
- Grant Access: ~200,000 gas
- Create Request: ~180,000 gas
- Approve Request: ~80,000 gas
- Check Access: ~30,000 gas (view function)

### Optimization Techniques Used
- Struct packing for storage efficiency
- Minimal string storage (use IPFS for large data)
- View/Pure functions for read operations
- Event emissions for off-chain indexing
- Soft deletes instead of storage deletion

## Testing

### Unit Tests Needed
```solidity
// MedicalRecords
✓ Should create record with valid data
✓ Should reject empty record name
✓ Should only allow owner to update
✓ Should change status correctly
✓ Should soft delete records

// AccessControl
✓ Should grant access with expiry
✓ Should revoke access
✓ Should prevent expired access
✓ Should check permissions correctly

// AccessRequest
✓ Should create request
✓ Should approve/reject request
✓ Should expire after 30 days
✓ Should allow cancellation

// PatientRegistry
✓ Should register patient
✓ Should register doctor
✓ Should verify doctor (admin only)
✓ Should update emergency contact
```

## Integration with Current System

These contracts are designed to work alongside the existing FastAPI backend:

**Current Setup**: FastAPI + SQLite (centralized)
**With Blockchain**: FastAPI + SQLite + Smart Contracts (hybrid)

**Integration Points**:
1. When creating a record in SQLite, also call `MedicalRecords.createRecord()`
2. When granting access in SQLite, also call `AccessControl.grantAccess()`
3. Listen to blockchain events and sync to SQLite
4. Use blockchain as source of truth for permissions
5. Use SQLite for fast queries and UI display

## Future Enhancements

- [ ] Multi-signature access grants
- [ ] Role-based access control (RBAC)
- [ ] Audit trail contract
- [ ] Token incentives for data sharing
- [ ] Cross-chain compatibility
- [ ] Zero-knowledge proofs for privacy
- [ ] Automatic access renewal
- [ ] Emergency access override

## License

MIT License - See individual contract files for details.

## Security Considerations

⚠️ **Important**: These contracts have NOT been audited. Before deploying to mainnet:
1. Conduct professional security audit
2. Implement comprehensive test coverage
3. Use formal verification tools
4. Deploy to testnet first
5. Implement emergency pause functionality
6. Set up monitoring and alerts
7. Consider upgradeability patterns

## Support

For integration questions or issues, refer to the main project documentation.
