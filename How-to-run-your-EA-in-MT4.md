Here is EA delivery.

I am explaining to you now about how you can run this EA on MT.

To install the EA on MT4, just copy the 2 files i sent you (ex4 file and mq4 file and just FYI the mq4 file is the source code file) to the Data Folder of your MT4 software.
If you do not know how to do it, please follow the instructions in the link below :

https://github.com/matharpa/ShareDoc/wiki/How-to-install-your-EA-or-Indicators-in-MT4-New-Build-600-and-above

After you have done the above, that means you have already install the EA into your MT4.

Now Let me explain how you run this EA in MT4.

Open your MT4 and go to your "Navigator Window".
If you do not know where your navigator window, goto "View" Menu in your MT4 and click on "Navigator" or simply you can just click "Ctrl-N" and the navigator window will show.
In your Navigator Window, expand the "Expert Advisors" and look for the EA that i sent you which is "LDE_MA_BB_EA".
Before you do anything, open a chart that you want to run the EA and select the timeframe for this chart (I assume you already how to open a chart and select a timeframe on it).
After this drag the "LDE_MA_BB_EA" from Navigator window and drop it in the open chart.
When it is drop on the chart, you will see a window open, this is the "Expert Advisors Properties" window.
In it you will see 4 tabs, which are About, Common, Inputs and Dependencies.
Ignore the About and Dependencies because there is no setting in it.
Now go to "Common" tab, in here "checked" these following items :
- Enable alerts
- Allow live trading
- Allow DLL imports
- Allow import of external experts

After this is done, now go to the "Inputs" tab.
This is the setting of your EA.
Here are the explanation of your EA setting input :
There are 3 Sections of the EA inputs :
1. Input Section : <<==== Moving Average Settings ====>>
- MA_Period : Period of Moving Average (it is set default to 5)
- MA_Shift : Shift of Moving Average (it is set default to 0)
- MA_Method : Method of Moving Average (it is set default to Smoothed)
- MA_Apply_To : Apply Price of Moving Average (it is set default to Weighted Price)

2. Input Section : <<==== Bollinger Bands Settings ====>>
- BB_Period : Bollinger Bands Period (it set default to 50)
- BB_Deviations : Bollinger Bands Deviation (it set default to 2.1)
- BB_Shift : Bollinger Bands Shift (it set default to 0)
- BB_Apply_To : Bollinger Bands Apply Price (it set default to Weighted Price)

3. Input Section : <<===== General Settings =====>> This section is to define any order/trade related input
- Entry Cross pips : Number of pips the MA to cross Middle BB above/below to enter trade (it is set default to 10)
- Exit Cross pips : Number of pips the MA to cross Middle BB above/below to exit trade (it is set default to 2)
- Lot Size Percent from Balance : Percent of Balance to determine/calculate the lotsize for a trade (it is set to default to 50)
- Fixed takeprofit in pips (0=no takeprofit) : Fixed Take profit in pips (it is set default to 200, if you set it to 0, that means no take profit)
- Trailing Stop in pips (0=no trailing stop) : Trailing Stop in pips (it is set default to 100, if you set it to 0, that means no trailing stop)
- Magic Number : this variable is a special variable so you can put this EA on many charts. Its functions is to differentiate each process on each chart/currency so each process will not interfere other process in other charts.
You can set this variable to any number as long as the number is different one to the other. So for example if you set "Magic Number" variable in EURUSD chart to 12345, in GBPUSD set it to different number for example 111 or in USDCHF you can set it different number for example 9676456.

After you are comfortable with your own setting, then you can click OK.

You will see that now there will be a text on the upper right side of your chart "LDE_MA_BB_EA" and there will be a smiley next to it.
If the smiley is "smiling" that means all is set and the EA is running.
But if the smiley is showing sad face that means you have not "Enable" the "Auto Trading" button.
To know if you have enabled the Auto Trading button, see if the Auto Trading button is green, if it is still red that means it is still disabled.
The Auto Trading button is located above your chart (above the selection of timeframe) and it will show Green (like "Play" button if Enabled or Red (like "Stop" button) if disabled.

One more info about the smiley that if there is sad face that means there are 2 possibilities that caused it :
1. It is because you have not Enabled the Auto Trading button like i explained above 
OR
2. You have not "checked" the "Allow Live Trading" option in the "Common" Tab when you open Expert Advisors Properties.

And last thing is to open "Expert Advisors Properties" anytime after you apply the EA on the chart, you can do that by right clicking on chart and choose "Expert Advisors" and choose "Properties".

After you have done all the above that means your EA is running now.
