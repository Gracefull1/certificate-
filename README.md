## How It Works

1. User enters student data in Excel  
2. Clicks "Mail Send" button  
3. VBA script:
   - Opens Word template  
   - Replaces Name and Course  
   - Saves certificate as PDF  
   - Sends email with attachment  

## How to Run

1. Open `CertificateAutomation.xlsm`
2. Enable Macros
3. Click **Mail Send** button
4. Certificates will be generated and emailed automatically

## Sample Data

| Name | Email | Course |
|------|------|--------|
| Arjun Kumar | arjun.test@example.com | Python |
| Priya Sharma | priya.demo@example.com | Data Analytics |

## Output

- PDF certificates generated for each student  
- Emails sent automatically with attachments  

## Notes

- Outlook must be configured properly  
- Use valid email IDs for sending emails  
- For testing, you can use dummy emails  

##  Future Improvements

- Add progress bar  
- Add status column (Sent/Failed)  
- Add error logging system  
- Support Gmail API (without Outlook)  

##  Author
p gopi

Your Name  
