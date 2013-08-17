HTTP method: `GET`

API URL: `"https://secure.powershop.co.nz/external_api/v2/accounts.{format}"`

Parameters: `none`

Description: The accounts API call returns information about the accounts and properties the
currently authenticated user has access to. It does not take any parameters.

Returns:
```
{ version = 2.0
  result = {
    first_name:  "John",
    last_name: "Doe",
    accounts: [
      account_number: 1234567890,  // the Powershop customer account number
      account_name: "Johns Power", // the Powershop customer account name
      account_balance: 100.50,
      properties: [
        consumer_id: 123456789, // the identifier for this property to pass back in API calls
        connection_number: "1234567890AAA", // the property's ICP number or NMI
        status: "inbound", // see notes section below
        status_detail: "waiting for switch from other retailer", // see notes section below
        available_api_calls: ["products", "purchase", "meter_readings", "usage_data"],
        address: {
          property_name: "The Mansion", // the customer defined property name
          flat_number: "A",
          street_number: "111",
          street_name: "Queen Street",
          suburb: "Te Aro",
          district: "Wellington",
          region: "Wellington",
          start_date: "2008-10-22",
          end_date: nil,
          unit_balance: 44,
          daily_consumption: 10,
          last_account_review_at: "2013-04-05 17:11:44",
          registers: [
            register_number: "123456AAA",
            description: "The big white box", // customer supplied description
            dials: 3,
            hidden: 0,
            last_reading_at: "2013-04-05 17:11:44",
            last_reading_value: 4432522,
            last_reading_type: "actual",     // either actual, customer, estimated or derived
            estimated_reading_value: 4432527 // estimated reading as of now
          ]
        }
      ]
    ]
  }
}
```
### Errors:

No specific errors returned by this method.

### Notes:

A customer may have several properties on the same account, and a user may also have access to
several separate Powershop customer accounts. Your user interface should allow for this possibility
by letting the user select which property they wish to work with, if they have more than one.
The account_name is often the name of the user themselves but not always, for example if there are
joint account holders, for business accounts.

The status field is one of the following values:

* active: the property is currently being supplied by Powershop
* inbound: the property is currently being switched to Powershop or the customer is in the process of moving in to the property
* outbound: the customer is currently being switched away from Powershop or the customer is in the process of moving out of the property
* archived: the property is no longer active with Powershop

A property's lifecycle is inbound → active → outbound → archived.

The status_detail field contains a text string when the property's status is either inbound or
outbound. This text details what stage the inbound or outbound process is currently in, for example,
“waiting for switch from other retailer.” This text string can be displayed directly to the user.
Note that you can only use the products and purchase API calls below on ICPs that have a status of
active. Trying to use them on other ICPs will return error message E009.

The account_balance field gives the current dollar balance of the account. Negative values mean
there is an amount owing (ie. some of the purchases and charges on the account have not yet been
paid for), positive values mean the account has an unused credit.

The unit_balance field gives the current kWh balance of the property. A negative value means that
the customer is that many units in arrears and will have to purchase power to make up the deficit at
the next account review. A positive value means the customer has purchased more power than they
have currently used.

A customer may hide a register if it is a “low use” register, for example a meter that is still physically present but that is no longer connected or used. This means you should generally not display it on your user interface.

Changes from v1: Replaces the customer API call. Returns the user name. Lists all accounts if the
user has access to more than one. Gives the account number, account name, and account balance
for each account. Returns the ID to use for other API calls for this property. Returns the ICP
number in the connection_number field rather than icp_number. Gives the API calls available for
each property, which may be less than the full set if the user does not have full rights to a particullar
property.