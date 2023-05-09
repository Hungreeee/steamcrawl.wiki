```python
set_steam_auth(*, steamLoginSecure: str)
```

Set the steamLoginSecure id as headers.

Parameters: 

- **steamLoginSecure**: The value of your steamLoginSecure cookie.

Returns: Nothing.

<br>

```python
get_listings(*, sortby: str='default', sortdir: str='desc', appid: str='', count: int=100)  -> pd.DataFrame
```

Get listings of items as in the community market listing.

Parameters: 

- **sortby**: Type of listings sorting. This includes 'default', 'price', 'quantity', and 'name'. The default value is 'default'.
- **sortdir**: Direction of listings sorting. This includes 'asc' and 'desc'. The default value is 'desc'.
- **appid**: Filter by app, given the id.
- **count**: Number of item listings to be displayed. The default value is 100. 

Returns: Listings of items given the chosen filters (parameters).

<br>

```python
get_all_appid(*) -> pd.DataFrame
```

Get the list of all apps id.

Parameters: *None*

Returns: List of all apps id.

<br>

```python
get_app_details(*, appid: str) -> pd.DataFrame
```

Get the details of an app given its id.

Parameters: 

- **appid**: The id of the app.

Returns: *Details of the app with the given id*.

<br>

```python
get_item_overview(*, item_name: str, appid: str) -> pd.DataFrame
```

Get the overview (median price, volume) of an item.

Parameters: 

- **item_name**: The precise market name of the item.
- **appid**: The id of the app.

Returns: The overview (median price, volume) of an item.

<br>

```python
get_price_history(*, item_name: str, appid: str) -> pd.DataFrame
```

Get the price history of an item.

Parameters: 

- **item_name**: The precise market name of the item.
- **appid**: The id of the app.

Returns: The price history of an item.

<br>

```python
get_market_history(*, count: int) -> pd.DataFrame
```

Get the market trading history of the user.

Parameters: 

- **count**: The number of entries that needs to be extracted from the market history.

Returns: The market trading history of the user.

> **Note:** When you run this function, a Chrome page will pop up. This is the normal behavior of selenium-wire, a package used in this method. 
<br>

```python
get_buysell_orders(*, item_name: str, appid: str) -> pd.DataFrame
```

Get the market trading history of the user.

Parameters: 

- **item_name**: The precise market name of the item.
- **appid**: The id of the app.

Returns: The buy/sell orders of an item in the market.

<br>

```python
get_itemname_id(*, item_name: str, appid: str) -> str
```

Get the id of an item given its name.

Parameters: 

- **item_name**: The precise market name of the item.
- **appid**: The id of the app.

Returns: The id of an item given its name.

> **Note:** When you run this function, a Chrome page will pop up. This is the normal behavior of selenium-wire, a package used in this method. 
<br>

```python
get_game_item_inventory(*, steamId: str, appid: str, count: int) -> pd.DataFrame
```

Get the game items from the inventory of an user.

Parameters: 

- **steamId**: The Steam ID64 of the user.
- **appid**: The id of the app.
- **count**: The number of entries that needs to be extracted from the inventory.

Returns: The game items from the inventory of an user.







