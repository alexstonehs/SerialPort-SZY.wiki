Welcome to the SerialPort-SZY wiki!

How to use:
```csharp
ZyCom com = new ZyCom( new ComConnInfo {Com = "COM2",Baud = 9600, DataBit = 8, Parity = Parity.None, StopBit = StopBits.One}););
com.Open();
com.DataReceived += ComOnDataReceived;

private void ComOnDataReceived(byte[] data)
{
  Console.WriteLine($"[{DateTime.Now}]Data received：{Encoding.ASCII.GetString(data)}");
}
///Send a data through serial port connection
void SendData(byte[] data)
{
  com.SendData(data);
}
```