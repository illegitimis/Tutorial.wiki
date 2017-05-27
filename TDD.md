+ 2010, Freeman & Pryce, **Growing Object-Oriented Software**, _Guided by Tests_, [1drv](https://1drv.ms/b/s!As0cxZAk26SzjMBnGhtcOwBkCZwT5Q), [amzn](https://www.amazon.com/Growing-Object-Oriented-Software-Guided-Tests/dp/0321503627/ref=pd_sim_14_44?_encoding=UTF8&pd_rd_i=0321503627&pd_rd_r=7T6NVGV6TN7BKEPAGYFA&pd_rd_w=6auH8&pd_rd_wg=Fmfw0&psc=1&refRID=7T6NVGV6TN7BKEPAGYFA)
+ [mocking with moq samples](https://1drv.ms/f/s!AnIyfO51kH7Nk2-MzT3eCed90XDe)
+ [mocking with moq slides](https://1drv.ms/b/s!AnIyfO51kH7Nk26pXdkFOO_LSPV-)

### Properties of a good unit test
|        properties of a        |                                                  good unit test                                                  |
|:-----------------------------:|:----------------------------------------------------------------------------------------------------------------:|
| atomic                        |                     should target a small piece of functionality,  hard to maintain otherwise                    |
| deterministic                 |                                         pass or fail,  never inconclusive                                        |
| repeatable                    |                    consistent with dependent objects changing,  time passing and between runs                    |
| order independent  & isolated | should not run be forced to run in a specific order, other tests or dependencies should not prevent test passing |
|              fast             |                                                    order of ms                                                   |
|         easy to setup         |                                             should not be cumbersome                                             |

[<<](https://github.com/illegitimis/Tutorial/wiki/)