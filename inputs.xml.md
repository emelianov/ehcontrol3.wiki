# inputs.xml

Parameter | Description | Default
----------|-------------|---------
address   | I2C device address | 63
init      | Init wrod for extender | 0
base      | `Hard-coded` Start number for pins | 100
sleeptime | Input query cycle time (mS) | 4000
input     | Sub-section |
pin       | pin number or A0| 0
name      | pin name | 0
gid       | pin global id | 0
inverse   | Inverse(1)/Normal(0) operation | 0
high      | `For A0 only` Gisteresis high level | 1000
low       | `For A0 only` Gisteresis low level | 500

```xml
<inputs>
<i2c>
<address>63</address>
<init>0</init>
<base>100</base>
</i2c>
<input>
<pin>16</pin><name>D0</name><gid>1200</gid>
<inverse>0</inverse>
</input>
<input>
<pin>5</pin><name>D1</name><gid>1201</gid>
<inverse>0</inverse>
</input>
<input>
<pin>4</pin><name>D2</name><gid>1202</gid>
<inverse>0</inverse>
</input>
<input>
<pin>0</pin><name>D3</name><gid>1203</gid>
<inverse>0</inverse>
</input>
<input>
<pin>2</pin><name>D4</name><gid>1204</gid>
<inverse>0</inverse>
</input>
<input>
<pin>14</pin><name>D5</name><gid>1205</gid>
<inverse>0</inverse>
</input>
<input>
<pin>12</pin><name>D6</name><gid>1206</gid>
<inverse>0</inverse>
</input>
<input>
<pin>13</pin><name>D7</name><gid>1207</gid>
<inverse>0</inverse>
</input>
<input>
<pin>15</pin><name>D8</name><gid>1208</gid>
<inverse>0</inverse>
</input>
<input>
<pin>9</pin><name>D11</name><gid>1211</gid>
<inverse>0</inverse>
</input>
<input>
<pin>10</pin><name>D12</name><gid>1212</gid>
<inverse>0</inverse>
</input>
<analog>
<pin>A0</pin><name>Light</name><gid>1300</gid>
<low>500</low><high>1000</high>
</analog>
</inputs>
```