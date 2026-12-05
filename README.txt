HRKedu PDF to Flip-book - setup guide
=====================================

FILES
  website/index.html                      Customer page (preview, price, licence)
  website/config.js                       Your rate and contact settings
  private/admin-license-tool.html         Makes licence codes. Admin only.
  private/admin-converter-no-licence.html Converts without a code. Admin only.

  Upload only the two files in "website". Keep "private" on your own computer.
  If you have already uploaded an earlier PDF-to-FlipBook.html to your website,
  delete it, because it converts for free.

FIRST-TIME SETUP
  1. Open private/admin-license-tool.html in Chrome or Edge on your computer.
  2. Open "First time here?", choose an admin password and create your key.
     Back up hrk-private-key.json. There is no password recovery.
     If you already have a key file, do not create a new one: choose it,
     type its password (or a new one if it never had one) and press Unlock.
     The tool remembers the encrypted key, so next time you type only the
     password. Always open the tool from the same place and browser.
  3. Set the rate, your payment link or bank details, and WhatsApp number.
  4. Under "Switch on your website page", choose website/index.html. A ready
     page with your settings and key built in is downloaded. Open it to test.
     It needs no config.js.
  5. To go live, upload that downloaded page, named index.html, to a folder on
     your host, for example /flipbook/, opened with https://.
     Website builders that do not accept .html uploads cannot host it; use a
     static host and link to it.

  After changing settings, make the ready page again and upload it.
  (Alternative: upload the untouched index.html with "Download config.js".)

EACH ORDER
  1. The customer chooses a price plan, pays, and sends the order code
     (HRKP-pages-...). "Open a PDF" stays hidden until they enter a key.
  2. Check that the money arrived.
  3. Open the tool, type your password, paste their message, and click
     "I received $5: create licence key". The reply is copied for you.
  4. Send it. The customer pastes the key, opens their PDF and creates the book.

WHAT A PLAN ALLOWS
  - PDFs up to the plan's page limit. A longer PDF shows "Your plan is only
    for up to ... pages".
  - By default 1 book, valid for 7 days after the key is issued. The same PDF
    can be created again during that time. You can change both for each key.
  - A key works only in the browser the order was made in. If a customer
    changes browser or clears its data, ask them to choose the plan again and
    send the new order code, then issue a new key.
  - Keys from the earlier single-PDF version no longer work.

RATE AND PLANS
  Default plans: 100, 200, 300 and 500 pages at $5 for each started block of
  100 pages ($5, $10, $15, $25).
  To change them: unlock the tool, edit the settings, make the ready page
  again and upload it. On another computer, use "Load my current config.js" first.

KNOWN LIMITS
  - You confirm payment and send keys by hand.
  - All checks run in the visitor's browser. Keys cannot be forged without your
    key file, but a skilled programmer could alter a copy of the page, or edit
    its stored data, to convert more than the plan allows. Preventing that
    needs a server.
  - Large PDFs use a lot of memory. The default limit is 800 pages.

OPEN-SOURCE SOFTWARE INCLUDED
  pdf.js, Mozilla Foundation, Apache License 2.0
  StPageFlip (page-flip), Nodlik, MIT License
