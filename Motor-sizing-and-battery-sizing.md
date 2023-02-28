### 6.1 Motor Sizing 
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(240, 246, 252); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(22, 27, 34); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">For our course project DC geared motor is required.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(240, 246, 252); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(22, 27, 34); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">T= μ x M x g x D/2 η Here,</p><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(240, 246, 252); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(22, 27, 34); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">μ= Coefficient of Friction</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">T= Load Torque in N-m (convert it into kg-cm)</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">D= Diameter of the pulley in m</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">g= acceleration due to gravity</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">η= Drive efficiency(assuming it as 0.9)</p><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">P= 2 x π x N x T/60 Here,</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">P= Power in watts/min</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">N= Revolutions per minute(speed)</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">T= Load Torque in kg-cm</p></li></ul>

Rated RPM at 12V | Rated Torque in Kg-cm at 12V
-- | --
1000 | 0.12
500 | 0.25
300 | 0.35
200 | 0.5
150 | 0.8
100 | 1.2
60 | 2
30 | 4
15 | 8
10 | 12
3.5 | 30

We will use the motor of 60RPM

### 6.2 Adapter Sizing



Sl.no | Components | Quantities | Operating voltage | Operating current of each component | Total current
-- | -- | -- | -- | -- | --
01 | DC geared motors | 1 | 12V | 300mA | 300×1= 300mA
02 | Arduino mega 2560 | 1 | 5V | 100mA | 100×1=100mA
03 | LED lighting | 1 | 3.6v | 30mA | 30x1=30mA
04 | Dual-Channel Relay Module | 1 | 5V | 70mA | 70x1=70mA
-- | -- | -- | -- | -- | --
* We Will use the adapter of 12V








