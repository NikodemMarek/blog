---
layout: post
title: "Livin' on the ledge"
date: 2026-12-05
categories: software finances thoughts
---
Having multiple different accounts in different banks, cash in your wallet in multiple currencies, and a bunch of invested assets on top of that makes it easy to loose track of your money. Ledger is a wonderful piece of software that makes the tracking possible, free, independent and enjoyable at the same time. Perfect for data nerds.

#### Why?

Do you have more that one bank account?

Do you want to know where is your money going?

Do you loose track of who owes you how much for what?

Do you want to keep the history of your transactions after you leave your current bank?

Do you want to know what happened to the cash, that you had in your walled?

Do you lack the power to query and report your finances in your bank app effectively?

Do you like plaintext?

Do you spend way too much time in front of the screen?

If your answer to any of the questions above is yes, there is a great chance you'll love (ledger)[https://ledger-cli.org/]. It is a very old (2003), and very powerful tool to manage your finances, the best part is that is it open-source, command line, and depends on structured plaintext files for input.

Obviously there is a lot of ledger implementations that sparked from the original ledger, namely (beancount)[https://github.com/beancount/beancount], (hledger)[https://hledger.org/], and (rustledger)[https://github.com/rustledger/rustledger] that I use personally. They differ a bit in features and implementation, but the core remains the same: plaintext files with your finances, that you can query with a powerful query language, similiar to SQL.

All the syntax from now, will be in beancount/rustledger format.

#### Basic concepts

- **Commodity** - usually currencies are your commodities (EUR, USD, PLN, etc.), but it could be anything countable, like stock you own, products you store in a warehouse, or even things like socks, forks and toothbrushes.
- **Account** - think of account like a container for commodities, your bank account is a type of account that stores money, however so is your wallet. In fact someone's wallet is also an account, that you can transfer commodities to and from.
- **Transactions** - it is a transfer of commodities between accounts, but nature abhors a vacuum, so we cannot create any. Commodities don't appear out of nothing, and don't disappear, every transaction must have an origin and a destination, with the balance preserved.

#### How to track your finances

First of all there is a decision to make: what exactly do I want to track? For me the answer was _everything_.

That meant creating a account for all the things I can transact on:

```beancount
Assets:Bank:Checking:<Banks>
Assets:Bank:Savings:<Banks>
Assets:Bank:Deposits
Assets:Brokerage:*
Assets:Cash:Wallet
Assets:Receivables:*
```
For the money I have.

```beancount
Income:Salary
Income:Bonus
Income:Interest:*
Income:Dividents
Income:Unknown
```
For the money I earn.

Income accounts are always subtracted from. Does not make sense? I was also confused at first but it actually makes total sense, let me try to explain. When you receive your salary, a balance on your checking account goes up, and remember, no void, so something has to go down. The thing that goes down is the `Income:Salary` account's balance. You can think of income as someone else's checking account, it needs to go down, so yours can go up.

```beancount
Expenses:Clothes
Expenses:Fees
Expenses:Food:*
Expenses:Health
Expenses:Maintenance
Expenses:Gifts
Expenses:Donations
Expenses:Taxes:*
Expenses:Taxes:Interest:*
Expenses:Transport
Expenses:Traveling
Expenses:Entertainment
Expenses:Unknown
... and many more
```
For the money I spend.

Expenses are always positive. It sould be obvious why, if you understood the last explanation.

The separation in my case is very granular, but you can make it as complicated as you like and/or need. The most extensive category, expenses, could be trimmed a lot. For example if you just want to know how much do you spend on traveling, create two accounts: `Expenses:Traveling` and `Expenses:Other`, you can always add more later.

The next step is to actually start tracking the flow of some commodities. For that we need to create a transaction:

```beancount
2026-12-05 * "Init"
  Assets:Wallet:Cash      100 PLN
  Equity:Opening-Balances

2026-12-05 * "Shopping at Żabka"
  Assets:Wallet:Cash      -15 PLN
  Expenses:Food:Groceries
```

First we recorded how much money do we actually have in our wallet, by creating a transaction between a special kind of account used to set the initial balances, and our wallet. And then we went to do some shopping at our beloved (Żabka)[https://en.wikipedia.org/wiki/%C5%BBabka], and recorded the transaction as an expense for groceries.

Now if we ask rustledger to report our balances, we can see that the cash we have in our wallet is now 85 PLN.

```
❯ rledger report main.beancount balances                                                                                                                           Account Balances
============================================================

Assets:Wallet:Cash
               85 PLN
Equity:Opening-Balances
             -100 PLN
Expenses:Food:Groceries
               15 PLN
```

#### Why do I find it helpful

I can easily find out how much money did I spend on what this month, check if this aligns with what I planned to spend. I can verify if I have lost any money from my wallet. I can see who owes me how much. But those are all generic examples, and you can argue that it can be done easily in another way, let me give you a better one.

Recently I wanted to see how much taxes do I have to pay. In Poland, and in may other countries, the law around that is very complicated, with the deductible things, the taxable things, the exceptions and etc. I could go through my transactions and calculate it all manually, but that would require me to learn something about finances (ugh). What I did instead, was giving Claude the reference to all my accounts (without the amounts stored), he produced a script for me, that I fed my ledger files to, and the output was a nice summary of how much do I own to the government, with the reasons, balances, percentages and the other complicated stuff. All I had to do was keep my records up to date.

Ledger concepts can be extended to almost anything you want, many people before have used it to track stock, project the value of their properties, keep inventory of their warehouses, etc.. I'm currently experimenting with using ledger to track the physical location of my belongings, I hope to write another blog post on the topic once I have the system figured out.
