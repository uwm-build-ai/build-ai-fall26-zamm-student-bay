# 🛒 My market

Everyone's listings, in one place: offers and requests, open until someone takes them.

[The marketplace](_marketplace.md)
{: .import }

[The class market](#)
{: .datagrid source="Listing" #my_list columns="what, side, when, price, unit, by, taken_by, stage" height="260" }

[One listing](#)
{: .form master="my_list" #one_listing title="🏷️ One listing — pick it in the list" }

{= my_list.row.description }
