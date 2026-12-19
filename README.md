# Commerce Paid API Endpoint

Commerce Paid API Endpoint is an Invision Community application by Deschutes Design Group LLC that adds a REST API endpoint for marking Commerce invoices as paid. External systems, such as an outside billing or payment platform, can use it to settle an Invision Community Commerce invoice without an administrator doing it by hand. Invoices paid through the endpoint are recorded and labeled "Paid by API" on the AdminCP invoice view.

## Features

- `POST /commercepaidapi/invoices/{id}/paid` REST API endpoint that marks a Commerce invoice as paid and returns the invoice.
- Works with API keys and with OAuth access tokens. With an OAuth token, the authorized member must be able to view the invoice.
- Error responses:
  - `2X299/1 INVALID_ID` (404): the invoice does not exist or the authorized member cannot view it.
  - `2X299/2 ALREADY_PAID`: the invoice is already marked paid.
- Records each invoice paid through the endpoint and shows the status "Paid by API" on the invoice in the AdminCP.

## Requirements

- Invision Community 4 with the Commerce application installed and enabled (the app uses the 4.x application and hook system).
- A PHP version supported by your Invision Community installation.
- A REST API key or OAuth client with access to the endpoint.

## Installation

1. Get the application from Deschutes Design Group LLC.
2. In the AdminCP, go to **System > Site Features > Applications** and install the application's `.tar` file.

## Configuration

The application has no settings of its own. To use the endpoint:

1. In the AdminCP, go to **System > REST & OAuth > API Keys**, create or edit an API key, and give it access to the **Invoices** endpoint of Commerce Paid API Endpoint.
2. Call the endpoint with the invoice ID, for example:

   ```bash
   curl -X POST "https://your-community.com/api/commercepaidapi/invoices/123/paid?key=YOUR_API_KEY"
   ```

## Support

For support, visit [https://deschutesdesigngroup.com](https://deschutesdesigngroup.com).

## License

This is source-available software, free to use. You may install and run it on your own sites and contribute improvements back through issues and pull requests. You may not copy, redistribute, resell, or use any part of it in other works without written permission from Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md) for the full terms.
