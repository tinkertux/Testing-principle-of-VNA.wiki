Welcome to the Testing-principle-of-VNA wiki!
VNA（Vector Network Analyzer， 矢量网络分析仪）的信号源在测试时产生一个连续扫频的正弦波，以此激励被测物（DUT，device under test），之后测量DUT的反射信号和传输信号。
VNA把被测物（无论是一条线、一个面或信号网络）当做二端口网络，由于其激励信号是扫频信号，在每一个频点均可得到被测端口的频率响应，VNA通过分析这些激励信号和响应信号，计算出被测端口S参数，再通过这些参数得到我们需要的量化参数值。