# Printer Problems

## Symptoms

- Job stuck in queue, printer offline, wrong output, printer missing, error codes

## Ask first

- Which printer? Is it only this user or everyone?
- Is the printer on, with no error on its own screen (paper, toner, jam)?
- Network or USB printer? Shared from a server?
- Did it ever work from this computer? What changed?

## Tier 1 steps

1. **Check the printer.** Power, paper, jams, toner, error on its display, network cable or Wi-Fi light.
2. **Restart the printer** and wait for it to fully ready itself.
3. **Clear the queue.** Settings > Printers & scanners > the printer > Open print queue > Printer > Cancel all documents.
4. **Make sure it is not set offline.** In the queue window, Printer menu > uncheck "Use Printer Offline".
5. **Check the default printer** and that the user picked the right one in the app.
6. **Restart the Print Spooler** (admin prompt):
    ```
    net stop spooler
    del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
    net start spooler
    ```
7. **Print a test page** (Printer properties > Print Test Page), then print from the real app.

## Tier 2 steps

1. **Ping the printer's IP.** Confirm it is reachable and the IP has not changed (DHCP). Prefer a static IP or reservation.
2. **Check the port.** Printer properties > Ports. Confirm the IP is correct, and the port type (Standard TCP/IP) is right.
    ```powershell
    Get-PrinterPort | Select Name, PrinterHostAddress
    ```
3. **List printers and jobs:**
    ```powershell
    Get-Printer
    Get-PrintJob -PrinterName "PrinterName"
    Remove-PrintJob -PrinterName "PrinterName" -ID 1
    ```
4. **Remove and re-add** the printer using the IP or the print server path (`\\printserver\printername`).
5. **Check the driver.** Remove the old driver (Print Server Properties > Drivers) and install the right one from the manufacturer or your approved source. Use the universal driver if allowed.
6. **Check the spooler service** is running and set to Automatic: `services.msc`.
7. **Look at events.** Event Viewer > Applications and Services Logs > Microsoft > Windows > PrintService > Admin.
8. **Check permissions** on a shared printer (Printer properties > Security) and that the user is in the right group.
9. **Known share errors.** Error `0x0000011b`, `0x00000709`, or `0x00000bcb` after Windows updates usually comes from print server or driver changes. Do not disable security settings to work around it. Escalate with the exact code.

## Verify

Print a test page, then print the real document from the user's app. Confirm output quality.

## Escalate if

- A print server problem affects many users
- Printer hardware needs service
- Driver or print queue changes must be deployed centrally
