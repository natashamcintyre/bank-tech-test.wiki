## Feedback from first submission.
_At the time of submission, my README included ["My approach to the problem"](https://github.com/natashamcintyre/bank-tech-test/wiki/My-approach-to-the-problem)._

Hi Natasha, thanks for submitting your Bank tech test!
This was a really good solution to the challenge! You’ve demonstrated a solid understanding of object oriented design as well as mocking. You’ve also shown that you think about trade-offs when structuring your code. Here’s my detailed feedback:

**Documentation**
- Nice README<sup>1</sup>! It’s really useful to see the thought process you went through when making coding decisions.
- The comments explaining what each of your classes do are helpful and often part of company coding style guidelines -- well done!

**Object-oriented design**
- You’ve nicely separated the concerns of printing statements, keeping a transaction history and managing deposits and withdrawals from each other.
- Your code is also well encapsulated -- things that need to be private are.
- You’ve opted to have the user specify the transaction dates. Arguably this is a bit dangerous -- what if they doctor it?
  - *I had considered this but incorrectly concluded that this was beyond the spec of the task (without writing that in my readme!). Now updated so that it is an optional argument should it need amending for any particular reason - this may still be a security issue (depending on how client intends to use app) and may need to be removed*

**Testing**
- Good job on getting 100% coverage and you’ve shown good use of mocking to isolate your unit tests!
- Consider testing some edge cases -- what if the balance becomes negative? Or what if someone deposits an amount with decimal numbers?
  - *I misunderstood the aim of the task and was trying to duplicate the exact input as shown in the spec. Now implemented both decimals and negatives in tests*
- You’re missing a feature test that shows that all of your classes work together
  - *This is now implemented and I have clarified this structure with a Makers coach*
- One could argue that by directly inspecting Account.transactions in your test, you’re testing state rather than behaviour.
  - _This led me to question my testing and do further research into tests, which went along the following lines.\
 **Questions** If I remove these two tests, I still get 100% coverage, presumably because they are tested within the print_statement and feature tests? Does this imply these could/should be private methods? But they need to be called from outside class so can't be private. This is actually also happening if I remove the #deposit? test from transaction_spec. I am clearly testing this twice too, but is this a problem, and what is the right approach to testing here?\
**Conclusion** - 100% coverage should be for unit tests. Feature testing comes afterwards to check all classes are working together appropriately. Remember that SimpleCov isn't necessarily smart and 100% isn't everything - make sure the testing is meaningful and covers edge cases_

**Minor**
- You could use symbols instead of strings for Transaction.type ✅ 
- You could make your life a little easier in prepare_transaction_row by formatting numbers using format strings. Right now your solution only works for whole integer amounts. ✅ 
- You don’t really need to store the transactions in an attribute of your Statement class -- you could pass them directly to the `display` method instead. It’s usually good to avoid storing unnecessary state because it’s a vector for bugs to creep in when if it gets inadvertently modified. ✅ 
- I feel like if you’re going to store the balance, you might as well store it inside the Transaction class just because it’s neater and easier to spot -- I had a hard time finding where it was coming from and it creates a dependency where your Statement class has implicit knowledge about how the Account class keeps a record of the balance. But regarding your reasoning in the README<sup>1</sup> -- it’s true that you don’t need to store the balance separately at all thereby avoiding bugs like calculations going out of things. I think banks actually do something like that in practice.
- I see that you were trying to reduce duplication by putting your doubles in a separate helper file. This was good thinking but in tests is the one place where duplication can be helpful. It makes it easier to see what a test is actually testing and to verify that the test is doing what you want.
  - *Whilst I did this partly to keep the code DRY, I also tried to reduce number of lines within the class because Rubocop was complaining about it. I have since researched and found some debate about this, including a suggestion that writing*
    ```
    def method_with_too_many_lines #rubocop:disable Metrics/MethodLength
      ...
    end
    ```
    *perhaps including a reason for why you have done this, as this communicates with other devs that this has been considered and justifies your reasoning.*

The only blocker is the missing feature test. All other comments are nice to haves. Once you’ve fixed that, feel free to resubmit for another coach review. And let me know if you have any questions about any of my comments, happy to chat. ✅ 

----------
NEXT STEPS

I am now looking into refactoring the Statement class as the way it processes the strings feels convoluted. My current thoughts are extracting the decision of whether the transaction is credit or debit to be the responsibility of the transaction class (perhaps it returns its details as a hash) which the Statement class can then format and 'stringify'. Let's see if it works.

--------
FOOTNOTE

<sup>1</sup>_At the time of submission, my README included ["My approach to the problem"](https://github.com/natashamcintyre/bank-tech-test/wiki/My-approach-to-the-problem)._