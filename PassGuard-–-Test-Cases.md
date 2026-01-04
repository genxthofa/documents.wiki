# PassGuard - Test Cases Document

This document outlines test cases for the PassGuard Secure Secret Sharing Platform.

---

## 1. Authentication Module

### 1.1 User Registration
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| AUTH-001 | Register with valid email and password | 1. Navigate to /register 2. Enter valid email 3. Enter password (min 8 chars, uppercase, lowercase, number) 4. Confirm password 5. Submit | Account created, verification email sent |
| AUTH-002 | Register with existing email | 1. Register with an email that already exists | Error: "Email already registered" |
| AUTH-003 | Register with weak password | 1. Enter password < 8 characters | Validation error displayed |
| AUTH-004 | Register with mismatched passwords | 1. Enter different passwords in password and confirm fields | Error: "Passwords don't match" |
| AUTH-005 | Register with invalid email format | 1. Enter email without @ or domain | Validation error for email format |

### 1.2 User Login
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| AUTH-010 | Login with valid credentials | 1. Navigate to /login 2. Enter valid email/password 3. Submit | Redirect to dashboard |
| AUTH-011 | Login with wrong password | 1. Enter valid email with wrong password | Error: "Invalid credentials" |
| AUTH-012 | Login with non-existent email | 1. Enter email not in system | Error: "Invalid credentials" |
| AUTH-013 | Login preserves session | 1. Login 2. Close browser 3. Reopen and navigate to app | User remains logged in (token in localStorage) |
| AUTH-014 | Logout clears session | 1. Click logout | Redirect to login, token removed |

### 1.3 Email Verification
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| AUTH-020 | Verify email with valid token | 1. Click verification link from email | Email verified, success message |
| AUTH-021 | Verify with expired/invalid token | 1. Use old or tampered token | Error: "Invalid or expired token" |

---

## 2. Secret Management Module

### 2.1 Create Secret
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SEC-001 | Create secret with minimal options | 1. Enter secret content 2. Submit | Secret created, share link generated |
| SEC-002 | Create secret with expiration (5 min) | 1. Enter content 2. Set expiry to 5 minutes 3. Submit | Secret expires after 5 minutes |
| SEC-003 | Create secret with expiration (1 day) | 1. Enter content 2. Set expiry to 1 day 3. Submit | Secret expires after 24 hours |
| SEC-004 | Create secret with view limit (1 view) | 1. Enter content 2. Set max views to 1 3. Submit | Secret becomes inactive after 1 view |
| SEC-005 | Create secret with view limit (5 views) | 1. Enter content 2. Set max views to 5 3. Submit | Secret becomes inactive after 5 views |
| SEC-006 | Create secret with passphrase | 1. Enter content 2. Enable passphrase 3. Enter passphrase 4. Submit | Secret requires passphrase to view |
| SEC-007 | Create secret with client/project tags | 1. Enter content 2. Add client name 3. Add project name 4. Submit | Secret displays with tags in dashboard |
| SEC-008 | Create secret with "never expire" | 1. Set expiry to "Never" | Secret has no expiration date |
| SEC-009 | Create empty secret | 1. Try to submit without content | Validation error: content required |

### 2.2 View Secret (External User)
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SEC-020 | View secret via share link | 1. Open share URL 2. View decrypted content | Content displayed, view counted |
| SEC-021 | View passphrase-protected secret | 1. Open share URL 2. Enter passphrase | Content displayed after correct passphrase |
| SEC-022 | Wrong passphrase | 1. Open share URL 2. Enter wrong passphrase | Error: "Invalid passphrase" |
| SEC-023 | View expired secret | 1. Open URL of expired secret | Error: "Secret not found or expired" |
| SEC-024 | View secret at max views | 1. Open URL after max views reached | Error: "Secret expired or view limit reached" |
| SEC-025 | View secret auto-clear timer | 1. View secret 2. Wait 5 minutes | Content clears automatically, "Secret Cleared" shown |
| SEC-026 | View secret - tab visibility | 1. View secret 2. Switch to another tab 3. Return | Content is blurred, click to reveal required |
| SEC-027 | Manual clear secret | 1. View secret 2. Click "Clear Now" button | Content clears, cannot be re-viewed |
| SEC-028 | Timer persists on refresh | 1. View secret 2. Note timer (e.g., 4:30) 3. Refresh page | Timer continues from ~4:30, not reset to 5:00 |
| SEC-029 | Go Back button - authenticated user | 1. Login 2. View secret from dashboard | "Go Back" button visible |
| SEC-030 | Go Back button - external user | 1. Open share URL without login | "Go Back" button NOT visible |

### 2.3 Dashboard / Your Secrets
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SEC-040 | View secrets list | 1. Navigate to dashboard | All user's secrets listed |
| SEC-041 | Filter by client name | 1. Select client from filter dropdown | Only secrets with that client shown |
| SEC-042 | Filter by project name | 1. Select project from filter dropdown | Only secrets with that project shown |
| SEC-043 | Filter by status (Active) | 1. Select "Active" status filter | Only active secrets shown |
| SEC-044 | Filter by status (Inactive) | 1. Select "Inactive" status filter | Only expired/inactive secrets shown |
| SEC-045 | Clear filters | 1. Apply filter 2. Click clear | All secrets shown again |
| SEC-046 | Copy share link | 1. Click copy icon on secret row | Link copied to clipboard |
| SEC-047 | View secret details modal | 1. Click info icon on secret | Modal opens with full details |
| SEC-048 | Delete secret | 1. Click delete 2. Confirm | Secret removed from list |
| SEC-049 | Real-time expiry update | 1. Create secret with 1 min expiry 2. Watch dashboard | Status changes to "Expired" automatically |
| SEC-050 | Pagination works | 1. Create >10 secrets | Pagination controls appear, navigation works |

### 2.4 Secret Details Modal
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SEC-060 | View expiration setting | 1. Open secret details | Shows "1 day", "1 week", etc. |
| SEC-061 | View share link | 1. Open details | Share link displayed with copy button |
| SEC-062 | View current/max views | 1. Open details | Shows "X / Y views" or "X / ∞" |
| SEC-063 | Share via email | 1. Click "Share via Email" 2. Enter recipient | Email sent with share link |
| SEC-064 | Share with app users | 1. Search user 2. Select 3. Share | User can see secret in "Shared with Me" |

---

## 3. Sharing Module

### 3.1 Email Sharing
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SHARE-001 | Share secret via email | 1. Open secret details 2. Click Share via Email 3. Enter recipient email 4. Send | Email delivered with professional template |
| SHARE-002 | Share with custom message | 1. Share via email 2. Add message | Message appears in email |
| SHARE-003 | Share with invalid email | 1. Enter invalid email format | Validation error |

### 3.2 App User Sharing
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SHARE-010 | Search app users | 1. Type email in search box | Matching users appear in dropdown |
| SHARE-011 | Share with selected users | 1. Search 2. Select users 3. Share | Users receive notification, see in "Shared with Me" |
| SHARE-012 | Revoke app user share | 1. Open details 2. Click revoke on user | User no longer has access |

### 3.3 Shared With Me
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SHARE-020 | View shared secrets list | 1. Navigate to "Shared with Me" | All secrets shared with user listed |
| SHARE-021 | View shared secret | 1. Click to view shared secret | Content displayed |

---

## 4. Email Notifications

### 4.1 Email Templates
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| EMAIL-001 | Welcome email format | 1. Register new account | Professional branded email received |
| EMAIL-002 | Password reset email | 1. Request password reset | Professional email with reset link |
| EMAIL-003 | Secret access notification | 1. Enable notifications 2. Have secret accessed | Detailed access notification with IP/time |
| EMAIL-004 | Secret expiry notification | 1. Enable notifications 2. Wait for secret to expire | Expiry notification received |
| EMAIL-005 | Secret share email | 1. Share secret via email | Professional share notification to recipient |
| EMAIL-006 | SMTP test email | 1. Test SMTP settings | Professional test success email |

### 4.2 Notification Settings
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| EMAIL-010 | Toggle access notifications | 1. Settings 2. Toggle "Notify on Access" | Setting saved, notifications sent/not sent accordingly |
| EMAIL-011 | Toggle expiry notifications | 1. Settings 2. Toggle "Notify on Expiry" | Setting saved |

---

## 5. Settings Module

### 5.1 User Settings
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SET-001 | Update notification preferences | 1. Navigate to Settings 2. Toggle options 3. Save | Settings persisted |
| SET-002 | Settings persist on reload | 1. Save settings 2. Reload page | Settings remain as saved |

### 5.2 SMTP Settings (Admin)
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SET-010 | Configure SMTP settings | 1. Enter server, port, credentials 2. Save | Settings saved |
| SET-011 | Test SMTP connection | 1. Configure SMTP 2. Click Test 3. Enter test email | Test email sent successfully |
| SET-012 | Invalid SMTP settings | 1. Enter wrong credentials 2. Test | Error message displayed |
| SET-013 | SMTP password masking | 1. Open SMTP settings with saved password | Shows "Password set" not actual password |

---

## 6. Security Features

### 6.1 Encryption
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SECUR-001 | End-to-end encryption | 1. Create secret 2. Check database | Content is encrypted, not plaintext |
| SECUR-002 | Encryption key transmission | 1. View network requests | Key included in response for authorized views |

### 6.2 Session Security
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SECUR-010 | JWT token expiration | 1. Login 2. Wait for token expiry | Automatic logout, redirect to login |
| SECUR-011 | Invalid token rejection | 1. Modify token in localStorage | API requests rejected |

### 6.3 View Secret Security
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| SECUR-020 | Content auto-clear (5 min) | See SEC-025 | Content not accessible after 5 min |
| SECUR-021 | Tab visibility protection | See SEC-026 | Content hidden when tab loses focus |
| SECUR-022 | Session storage persistence | 1. View secret 2. Refresh 3. Check timer | Timer state maintained across refresh |

---

## 7. UI/UX Validation

### 7.1 Responsive Design
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| UI-001 | Desktop layout | 1. View on desktop (>1024px) | Full layout with sidebar |
| UI-002 | Tablet layout | 1. View on tablet (768-1024px) | Adapted layout |
| UI-003 | Mobile layout | 1. View on mobile (<768px) | Stacked layout, hamburger menu |

### 7.2 Loading States
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| UI-010 | API loading indicators | 1. Submit forms | Loading spinner shown |
| UI-011 | Skeleton loading | 1. Navigate to dashboard | Skeleton UI while loading |

### 7.3 Error Handling
| ID | Test Case | Steps | Expected Result |
|----|-----------|-------|-----------------|
| UI-020 | Network error handling | 1. Disconnect network 2. Try action | User-friendly error message |
| UI-021 | Form validation errors | 1. Submit invalid form | Clear error messages per field |

---

## 8. API Testing

### 8.1 Authentication Endpoints
| Endpoint | Method | Test Cases |
|----------|--------|------------|
| `/api/auth/register` | POST | Valid/invalid registration |
| `/api/auth/login` | POST | Valid/invalid login |
| `/api/auth/logout` | POST | Logout clears session |
| `/api/auth/verify-email` | POST | Token validation |

### 8.2 Secrets Endpoints
| Endpoint | Method | Test Cases |
|----------|--------|------------|
| `/api/secrets` | GET | List with pagination/filters |
| `/api/secrets` | POST | Create secret |
| `/api/secrets/{id}` | GET | Get single secret |
| `/api/secrets/{id}` | DELETE | Delete secret |
| `/api/secrets/view` | POST | View secret by token |
| `/api/secrets/{id}/shares` | GET/POST | Manage shares |

### 8.3 Settings Endpoints
| Endpoint | Method | Test Cases |
|----------|--------|------------|
| `/api/settings` | GET/PUT | User settings |
| `/api/admin/smtp` | GET/PUT | SMTP settings |
| `/api/admin/smtp/test` | POST | Test SMTP |

---

## Test Environment Setup

### Prerequisites
- Node.js 18+
- .NET 8 SDK
- SQLite database
- SMTP server access (for email tests)

### Test Accounts
| Role | Email | Password |
|------|-------|----------|
| Admin | rajiv@thofatechnologies.com | Admin@123 |
| Test User 1 | (create during testing) | (set during testing) |
| Test User 2 | (create during testing) | (set during testing) |

### Test Data
- Create secrets with various expiration times (5 min, 1 hour, 1 day)
- Create secrets with view limits (1, 5, unlimited)
- Create secrets with/without passphrase
- Create secrets with client/project tags

---

## Notes for Testers
1. **Timer Tests**: For tests involving timers (expiry, auto-clear), use shorter intervals to speed up testing
2. **Email Tests**: Verify email templates render correctly in multiple email clients (Gmail, Outlook, etc.)
3. **Security Tests**: Do NOT store real sensitive data in test secrets
4. **Regression**: After any code changes, run through critical path: Register → Login → Create → View → Share
