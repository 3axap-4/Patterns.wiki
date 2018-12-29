# Strategy Pattern
In computer programming, the strategy pattern (also known as the policy pattern) is a behavioral software design pattern that enables selecting an algorithm at runtime. Instead of implementing a single algorithm directly, code receives run-time instructions as to which in a family of algorithms to use. 

# Implementation details
My implementation contains a set of classes.
![strategy](https://user-images.githubusercontent.com/14804779/50540092-8d9a1580-0b9c-11e9-9527-a0c17817f9d5.png)

Where **Gof.Patterns.BLL.MessageManager** contain private property _senders_ that represented as a dictionary with set of implementations of **Gof.Patterns.Contract.IMessageSender** that contains a different strategies (different ways of user notification)

# Useful Links
* [Wiki](https://en.wikipedia.org/wiki/Strategy_pattern)
