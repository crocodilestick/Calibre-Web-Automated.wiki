# 📚 Auto-Send System
**Currently only in :dev version**

The Auto-Send System automatically delivers newly ingested books to users' eReaders via email, eliminating the need for manual downloads and transfers.

## 🌟 Overview

When books are added to your Calibre-Web Automated library, the Auto-Send System can automatically email them to users' registered eReader email addresses. This seamless integration ensures that new content appears on eReaders without any user intervention.

## ⚙️ How It Works

1. **📥 Book Ingestion**: When a new book is added to the library (via upload, import, or automated processes)
2. **⏰ Processing Delay**: The system waits for a configurable delay (default: 5 minutes) to allow for metadata fetching and processing
3. **📧 Auto-Send Execution**: Books are automatically sent to all users who have:
   - Auto-send enabled in their profile
   - A valid eReader email address configured
   - The appropriate eReader format preference set

## 👤 User Configuration

### 🔄 Enabling Auto-Send

Users can enable auto-send in their profile settings:

1. Navigate to **User Profile** → **Edit Profile**
2. Check the **"Auto-send books to eReader"** checkbox
3. Configure your **eReader email address** (e.g., `yourname@kindle.com` for Kindle)
4. Set your preferred **eReader format** (EPUB, MOBI, AZW3, etc.)
5. Save your profile

### 📱 eReader Email Addresses

Different eReader devices use different email addresses:

- **📖 Kindle**: `yourname@kindle.com` (found in your Amazon account settings)
- **🌊 Kobo**: Usually your regular email address
- **📚 Other devices**: Consult your device documentation

### 📄 Supported Formats

The system supports sending books in various formats:
- **📘 EPUB** - Universal format, works with most eReaders
- **📕 MOBI** - Kindle legacy format
- **📗 AZW3** - Kindle enhanced format
- **📙 KEPUB** - Kobo enhanced format
- **📄 PDF** - Universal document format

## 🔧 Administrator Configuration

### ⚙️ Auto-Send Settings

Administrators can configure the Auto-Send System in **CWA Settings**:

- **⏰ Auto-Send Delay**: Time to wait before sending (1-60 minutes)
  - Allows time for metadata processing and format conversion
  - Default: 5 minutes
  - Recommended: 5-10 minutes for optimal performance

### 📧 Email Configuration

The Auto-Send System uses Calibre-Web's existing email configuration:

1. Navigate to **Admin** → **Configuration** → **E-mail**
2. Configure SMTP settings:
   - **🌐 SMTP Hostname**: Your email provider's SMTP server
   - **🔌 SMTP Port**: Usually 587 for TLS or 465 for SSL
   - **🔒 Encryption**: Enable TLS or SSL
   - **👤 SMTP Login**: Your email address
   - **🔑 SMTP Password**: Your email password or app password

### 🌐 Popular Email Provider Settings

#### 📧 Gmail
- **🌐 SMTP Hostname**: `smtp.gmail.com`
- **🔌 SMTP Port**: `587`
- **🔒 Encryption**: TLS
- **⚠️ Note**: Use an app password, not your regular password

#### 📧 Outlook/Hotmail
- **🌐 SMTP Hostname**: `smtp-mail.outlook.com`
- **🔌 SMTP Port**: `587`
- **🔒 Encryption**: TLS

#### 📧 Yahoo Mail
- **🌐 SMTP Hostname**: `smtp.mail.yahoo.com`
- **🔌 SMTP Port**: `587` or `465`
- **🔒 Encryption**: TLS or SSL

## 🎯 System Behavior

### 🚀 When Auto-Send Triggers

Auto-send activates for:
- ✅ Newly uploaded books
- ✅ Books imported via automated processes
- ✅ Books added through the web interface
- ❌ Existing books (re-sending existing books requires manual action)

### 🔄 Processing Order

1. **📥 Book Ingestion**: Book is added to the library
2. **🏷️ Metadata Processing**: Auto-metadata fetch runs (if enabled)
3. **🔄 Format Conversion**: Auto-convert runs (if enabled and needed)
4. **⏰ Delay Period**: System waits for the configured delay
5. **📧 Auto-Send**: Books are sent to eligible users

### 👥 User Eligibility

A user receives auto-sent books when:
- ✅ Auto-send is enabled in their profile
- ✅ Valid eReader email address is configured
- ✅ User has access to the book (not restricted by tags, etc.)
- ✅ Book is available in user's preferred format (or convertible to it)

## 🔧 Troubleshooting

### 📧 Books Not Being Sent

**👤 Check User Settings:**
- Verify auto-send is enabled in user profile
- Confirm eReader email address is correct
- Ensure preferred format is set

**📧 Check Email Configuration:**
- Test email settings in **Admin** → **Configuration** → **E-mail**
- Verify SMTP credentials are correct
- Check if email provider requires app passwords

**📚 Check Book Status:**
- Ensure book finished processing (metadata, conversion)
- Verify book is in user's preferred format
- Check if user has access permissions to the book

### ⏰ Delayed Sending

- Auto-send waits for the configured delay period
- Books may be queued if metadata fetching or conversion is running
- Check **CWA Settings** for current delay configuration

### 📄 Format Issues

- If user's preferred format isn't available, check auto-convert settings
- Some formats may not be compatible with certain eReaders
- Consider setting up format conversion chains

## 💡 Best Practices

### 👤 For Users
- Use device-specific email addresses when available
- Choose formats optimized for your eReader
- Test with a single book before enabling for all content

### 🔧 For Administrators
- Set reasonable auto-send delays (5-10 minutes)
- Configure reliable email settings with proper authentication
- Monitor email sending limits from your provider
- Consider setting up dedicated email accounts for book sending

### 📧 Email Provider Considerations
- Some providers have daily sending limits
- Use app passwords when required (Gmail, Yahoo, etc.)
- Consider using dedicated email services for high-volume sending
- Monitor spam folder in case emails are filtered

## 🔗 Integration with Other Features

### 🏷️ Auto-Metadata Fetch
- Auto-send waits for metadata processing to complete
- Ensures books have proper titles and author information when sent

### 🔄 Auto-Convert
- Books are converted to user's preferred format before sending
- Auto-send waits for conversion to complete

### 📥 Enhanced Ingest System
- Works seamlessly with automated book ingestion
- Processes books from watch folders, imports, and uploads

## ⚙️ Technical Details

### 💾 Database Tables
- User preferences stored in `user` table
- Send history tracked for troubleshooting
- Integration with existing Calibre-Web email system

### 📋 Task Processing
- Auto-send runs as background tasks
- Queued to prevent overwhelming email servers
- Respects email provider rate limits

### ⚠️ Error Handling
- Failed sends are logged for administrator review
- Automatic retry mechanisms for temporary failures
- User notification for persistent delivery issues

## 🔒 Security Considerations

- 🔐 Email credentials are stored securely
- ✉️ User email addresses are validated
- 📚 Books are only sent to authenticated users
- 🛡️ Respects existing access controls and restrictions

---

*🛠️ For technical support or feature requests, please refer to the project documentation or contact your system administrator.*
