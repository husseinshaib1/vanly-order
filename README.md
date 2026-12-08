# Vanly order page

The page shops open from their Vanly order link to send an order to their van driver.

It is a single static page. It talks to the Vanly database only through two public functions
(`shop_order_page` and `submit_shop_order`), using the database's public key. It can not read or
change anything else. Each shop's link carries a secret code after `#`, so the code is never sent
to this host.
