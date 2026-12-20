Y go fatals on concurrent map read / writes ?


Availability can be restored, but data integrity may be irreversible.

Imagine a payment service receives a request to withdraw ₹800 from an account with ₹1,000.
- Crash before payment — The container restarts, and the customer can retry.
- Silent corruption — The service sends ₹800 but incorrectly saves the balance as ₹1,000. The customer can withdraw the same money again.
Restarting the container restores the service, but it won’t bring back the money already sent.
