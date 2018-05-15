Zephyr IP stack has, expectedly, different send and receive paths.

The general processing structure of the stack is that there're separate receive (RX) and transmit (TX) threads. (1 thread each in the default case, or separate RX and TX threads for different traffic classes (TC) with different priorities, if enabled. Also, after TC support was introduced, explicit RX/TX threads were replaced with work queues, each serviced by its own thread anyway.)

However, not all processing happens in the dedicated RX/TX threads (and this fact is actually a alleged source of problems in the stack):

1. On the receive path, majority of processing happens in the dedicated RX thread. However, user callbacks are called from it either. Thus, unlike the main flow of the application, which happens in its own thread (usually, the main thread), receive callbacks happen in the context of IP stack RX thread.https://github.com/zephyrproject-rtos/zephyr/issues/5857#issuecomment-389262183
2. On the send path, the majority of initial data processing happens in the context of the calling, user thread. Only when the send data is properly "formatted" as packets and support data structures, the packets are handed over to the TX thread.
3. Some (delayed) processing is also "offloaded" to the system workqueue (which is backed by its own thread).

Thus, at least following threads interact in the IP stack: user thread, RX thread, TX thread, system workqueue thread. This may raise concerns if they all are properly synchronized to avoid concurrency issues.
 