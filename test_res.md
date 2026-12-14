WebSocket Performance and Message Delivery Test Report

Project: SEKyU Dashboard Module

Test Subject: Pusher vs. Flask-SocketIO

Test Date: November 29, 2026

Test Type: Message Delivery Latency and Performance Testing

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

1\. Introduction

This test was conducted to evaluate and compare the message delivery performance of two real-time communication implementations used in the SEKyU Dashboard Module: the existing Pusher implementation and the newly implemented Flask-SocketIO solution.

The primary objective was to measure the time required for messages to travel from the server-side application to the connected web client. The test also evaluated the observed message reception rate and consistency of delivery latency.

Both implementations were tested using 100 messages transmitted at 100-millisecond intervals using the same device. The receiving web client recorded the delivery latency of each message using JavaScript's Date.now() function.



2\. Testing Methodology

2.1 Test Configuration

The following parameters were used for both tests:

Parameter	Configuration

Total messages	100

Message interval	100 milliseconds

Message transmission rate	Approximately 10 messages/second

Receiving endpoint	Connected web client

Latency measurement	Client-side timestamp comparison

Measurement unit	Milliseconds (ms)



2.2 Testing Procedures

Pusher Implementation

1\.	The test function generated 100 messages containing a unique run ID, sequence number, and transmission timestamp.

2\.	Each message was transmitted through the Pusher communication channel.

3\.	The connected web client subscribed to the designated Pusher channel.

4\.	Upon receiving a message, JavaScript calculated the delivery latency by comparing the reception timestamp with the original transmission timestamp.

5\.	The recorded latency measurements were collected and analyzed.

Flask-SocketIO Implementation

1\.	The test function generated 100 messages containing a unique test run ID, sequence number, and transmission timestamp.

2\.	Messages were transmitted through the Flask-SocketIO communication channel under the /status namespace.

3\.	The connected web client listened for the socketio\_latency\_test event.

4\.	Upon receiving a message, JavaScript calculated the delivery latency.

5\.	The recorded measurements were collected and analyzed.





3\. Test Results

3.1 Pusher Performance Test

The Pusher implementation was evaluated using 100 test messages transmitted through its existing communication channel.

Performance Metric	Result

Total messages transmitted	100

Messages received and logged	100

Observed reception rate	100%

Average latency	48.23 ms

Minimum latency	39.00 ms

Maximum latency	71.00 ms

Median latency	48.00 ms

95th percentile latency	51.05 ms



&#x09;

Result Analysis:

The Pusher implementation successfully recorded all 100 test messages, achieving an observed reception rate of 100%.

The average delivery latency was 48.23 milliseconds, while the median was 48.00 milliseconds. Most messages were delivered within a relatively narrow latency range, although occasional increases were observed, with the highest recorded latency reaching 71.00 milliseconds.

Overall, Pusher demonstrated consistent message delivery under the tested conditions, with an average latency of approximately 48 milliseconds.













3.2 Flask-SocketIO Performance Test

The Flask-SocketIO implementation was evaluated using the same number of messages and transmission interval as the Pusher test.

Performance Metric	Result

Total messages transmitted	100

Messages received and logged	100

Observed reception rate	100%

Average latency	2.87 ms

Minimum latency	1.97 ms

Maximum latency	15.31 ms

Median latency	2.67 ms

95th percentile latency	3.43 ms

Result Analysis:

The Flask-SocketIO implementation successfully recorded all 100 test messages, also achieving an observed reception rate of 100%.

The average delivery latency was 2.87 milliseconds, with a median of 2.67 milliseconds. Most messages were delivered within approximately 2–3 milliseconds. The highest recorded latency was 15.31 milliseconds, which occurred during the initial message transmission.

The results indicate that Flask-SocketIO achieved significantly lower message delivery latency than the existing Pusher implementation under the tested conditions.



4\. Comparative Performance Analysis

The following table presents the consolidated results of both implementations.

Performance Metric	Pusher	Flask-SocketIO

Total messages	100	100

Messages received	100	100

Observed reception rate	100%	100%

Average latency	48.23 ms	2.87 ms

Minimum latency	39.00 ms	1.97 ms

Maximum latency	71.00 ms	15.31 ms

Median latency	48.00 ms	2.67 ms

95th percentile	51.05 ms	3.43 ms

4.1 Latency Comparison

The Flask-SocketIO implementation achieved an average delivery latency of 2.87 milliseconds, compared with 48.23 milliseconds for Pusher.

This represents an approximately 94.06% reduction in average message delivery latency.

In terms of average measured latency, Flask-SocketIO delivered messages approximately 16.82 times faster than Pusher.

4.2 Message Reception Comparison

Both implementations successfully recorded all 100 transmitted messages during their respective tests.

Implementation	Messages Received	Reception Rate

Pusher	100/100	100%

Flask-SocketIO	100/100	100%

Neither implementation showed missing messages in the recorded test results.

4.3 Latency Consistency

The Pusher implementation recorded latency values ranging from 39.00 to 71.00 milliseconds.

In comparison, Flask-SocketIO recorded latency values ranging from 1.97 to 15.31 milliseconds.

Although Flask-SocketIO experienced an initial latency spike, its subsequent measurements remained relatively consistent, generally falling within the 2–3 millisecond range.



5\. Conclusion

Based on the conducted performance tests, both Pusher and Flask-SocketIO successfully delivered and recorded all 100 test messages, achieving an observed reception rate of 100%.

However, the Flask-SocketIO implementation demonstrated substantially better message delivery performance, achieving an average latency of 2.87 milliseconds compared with Pusher's 48.23 milliseconds.

The results indicate that Flask-SocketIO reduced average message delivery latency by approximately 94.06%, demonstrating a significant improvement in responsiveness under the tested conditions.

These findings support the use of Flask-SocketIO as the real-time communication solution for the SEKyU Dashboard Module, particularly for applications requiring responsive device status updates and frequent message delivery.



