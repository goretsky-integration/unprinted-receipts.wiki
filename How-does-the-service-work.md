# User side
Go to [Shift Manager](https://shiftmanager.dodopizza.ru/Managment/ShiftManagment), where there's a section for each cash register. In each section, there are buttons labeled "Refunds", "Not printed receipts" and "Not paid". Click on "Not printed receipts" (actually, all these sections lead to the same page, so keep that in mind).
![Shift manager index page](https://i.imgur.com/rDxsGmM.png)

A list of orders will open. Here, we're interested in two columns: "Order Number" and "Order Amount".
![Orders without printed receipts](https://i.imgur.com/vrGkY3z.png)

# Technical side
Make HTTP GET request to https://shiftmanager.dodopizza.{country_code}/Managment/ShiftManagment/PartialIndex
You will receive following HTML:
![Shift management partial index page](https://i.imgur.com/kw7Zahb.png)

Find all "a" tags that lead to orders list page.
[Example](https://github.com/goretsky-integration/unprinted-receipts/blob/main/src/parsers/shift_management.py)

Make HTTP GET request to https://shiftmanager.dodopizza.ru/Managment/ShiftManagment/ZReport?cashBoxId={cash_box_id}&shiftId={shift_id}
Retrieve all order's numbers and prices.
