```mermaid

stateDiagram
    [*] --> Step_1
    [*] --> Step_2
    [*] --> Step_3
    [*] --> Step_4

    Step_1 --> Functional_Requirements
    Step_1 --> Non_Functional_Requirements

Step_2 --> Message_Models
Step_2 --> Topics,Partitions_and_Brokers
Step_2 --> Consumer_Groups
Step_2 --> High_Level_Design

Functional_Requirements --> Producers_send_messages_to_message_queue
Functional_Requirements --> Consumers_consume_messages_from_message_queue
Functional_Requirements --> Message_can_be_repeatedly_consumed
Functional_Requirements --> Message_Ordering

Non_Functional_Requirements --> Configurable_throughput_and_latency
Non_Functional_Requirements --> Scalable
Non_Functional_Requirements --> Persistent_and_durable



```