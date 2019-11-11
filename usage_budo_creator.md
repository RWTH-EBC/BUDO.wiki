## Initialize BUDO Creator

The `Excel-Table` folder contains two Excel tables (`BUDO_Creator_Master.xlsm` and `BUDO_Creator.xlsm`). We recommend to start the user (`BUDO_Creator.xlsm`). This contains all functions of the master. However, this is better organized and for a user, all unnecessary tables are hidden.

When you open the `BUDO_Creator.xlsm`, you will be asked if you want to load the database. This can be helpful when opening the database for the first time. With a click on `yes`, the database is loaded. Caution: this process may take longer.

![BUDO first prompt](./Resources/Images/BUDO_1.PNG)

You start at the `BUDO key` worksheet, where you can create your individual BUDO keys. Let's switch to the `Save` worksheet. Here you can configurate the BUDO Creator. You have five buttons and eight settings (where only three settings are switched active).

First, we explain the individual settings. `Number of data points` sets how many data points should be stored in this table. Set this number as high as possible. A change is only possible in a complicated way.

`Language` changes the Creator language. Currently English and German are implemented as languages. French and Spanish are planned as additional languages. The language of the tool changes immediately when another language is selected.

The default to which the Creator translates can be set under `Translation in schema`. Currently only the BUDO Schema is available. The Creator shall be extended to further schemas (VDI 3814, AMEV, Brick Schema, IFC 4 etc.).

In the following settings, you can set the separators to be used for BUDO, Categories or Specification. This is not yet implemented.

The other settings allow to hide unused categories and not to use them. This is also not implemented yet.

Now we introduce the five buttons. 
`Load Database` loads all vocabulary from our database. This takes a minute or more.

`Set Number` sets the `Number of data points` in the `BUDO key` worksheet. This includes all formulas, that are needed. Caution: Use only at the beginning for initializing. If you use it later, this function overwrites the first `Number of data points` lines.

If you change the the `Language`, the creator changes only the newly added descriptions (e.g. `boiler`). In order to change the already created descriptions into the desired language, the button `Change language` can be pressed. The Creator goes through all lines and changes the language accordingly.

Despite all the development work, names and abbreviations in the BUDO schema also change. To take care of this, the button `Update changes` was introduced. This changes all names to the current standard. So the Creator can be used without hesitation.

The button `Init Table` uses all functions described above one after the other. Here the user always has the possibility to cancel individual functions.

The button `Init Table` uses all functions described above one after the other. Here the user always has the possibility to cancel individual functions. The BUDO Creator goes through the functions in the following order:
* `Load Database`
* `Set number`
* `Update changes`
* `Change Language`

![BUDO settings](./Resources/Images/BUDO_2.PNG)