# Python for finance

Notebooks for the course **Data Analytics and Financial Modeling**, MSc Finance & Investment Banking, Grenoble Ecole de Management.

## Welcome

Welcome to Data Analytics and Financial Modeling!

In this course you'll learn Python by using it on real finance problems: valuing a company, measuring the risk of a portfolio, pulling numbers from company reports into Excel. By the end, you'll be able to build these tools yourself and check that their numbers are right. You don't need any programming experience: we start from zero, with AI as a helper along the way.

The course has two parts. The first sessions are the foundations: Python through finance problems, one question per session. Then come the projects, which you'll pick together as a class, from case studies in corporate finance, markets and automation.

**Before Session 1, read [Getting set up](getting-set-up.md).** Part 1 takes 5 minutes and gets you into Google Colab, where we do all the work: there's nothing to install. Part 2 is only for some projects later on, so you can skip it for now.

If there's an area of finance you'd especially like to work on, tell me in class. Your ideas will help shape the projects.

## How to use a notebook

1. Click the **Open in Colab** link of the notebook (on Moodle or in the table below).
2. Sign in with your Google account. Nothing to install.
3. To keep your work: **File > Save a copy in Drive**. You work on your copy; this repo does not change.

Data files are in `data/`. The notebooks load them directly from this repo.

## Sessions

After each session, the **completed version** of its notebooks is added: every blank filled, every answer written, with the outputs. Do the notebook first: reading an answer teaches much less than finding it.

| Session | Notebook | Completed version |
|---|---|---|
| 0 | Live demo, Apple diluted EPS from SEC filings: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-0/apple_eps_demo.ipynb) |  |
| 1 | 1a Time value of money: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/1a_time_value_of_money.ipynb)<br>1b Company A: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/1b_company_a.ipynb)<br>1c Company B: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/1c_company_b.ipynb) | [1a](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/solutions/1a_time_value_of_money_solution.ipynb) · [1b](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/solutions/1b_company_a_solution.ipynb) · [1c](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/solutions/1c_company_b_solution.ipynb) |
| 2 | 2a From lists to arrays: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-2/2a_from_lists_to_arrays.ipynb)<br>2b AI wrote it. Is the number right?: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-2/2b_client_portfolio.ipynb)<br>2c Minimum risk: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-2/2c_minimum_risk.ipynb) | [2a](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-2/solutions/2a_from_lists_to_arrays_solution.ipynb) · [2b](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-2/solutions/2b_client_portfolio_solution.ipynb) · [2c](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-2/solutions/2c_minimum_risk_solution.ipynb) |
| 3 | 3a pandas on real prices: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/3a_pandas_on_real_prices.ipynb)<br>3b The discount rate: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/3b_cost_of_equity.ipynb)<br>3c Where does the profit come from?: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/3c_read_the_pdf.ipynb)<br>3d What is Apple worth?: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/3d_what_is_it_worth.ipynb) | [3a](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/solutions/3a_pandas_on_real_prices_solution.ipynb) · [3b](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/solutions/3b_cost_of_equity_solution.ipynb) · [3c](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/solutions/3c_read_the_pdf_solution.ipynb) · [3d](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-3/solutions/3d_what_is_it_worth_solution.ipynb) |
| 4 | 4a NPV, IRR and Goal Seek: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-4/4a_goal_seek_in_python.ipynb)<br>4b How much can the banks lend?: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-4/4b_debt_capacity.ipynb)<br>4c What can 3G pay for Skechers?: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-4/4c_what_can_3g_pay.ipynb)<br>**Homework 1, Your company** (due 31 January 2027): [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/homework/your_company.ipynb) | [4a](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-4/solutions/4a_goal_seek_in_python_solution.ipynb) · [4b](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-4/solutions/4b_debt_capacity_solution.ipynb) · [4c](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-4/solutions/4c_what_can_3g_pay_solution.ipynb) |

## Homework

Individual, 40% of the grade. Due dates and submission on Moodle.

| Homework | After | Notebook |
|---|---|---|
| 1 | Session 4, due 31 January 2027 | Your company: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/homework/your_company.ipynb) Your company is on Moodle. | [1a](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/solutions/1a_time_value_of_money_solution.ipynb) · [1b](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/solutions/1b_company_a_solution.ipynb) · [1c](https://colab.research.google.com/github/niparis/gem-python-finance/blob/main/session-1/solutions/1c_company_b_solution.ipynb) |

## Cards

Three one-page references. A new section is added every session.

- [Python card](python-card.md): what each piece of Python means
- [Checks card](checks-card.md): how to know a number is right
- [Spec card](spec-card.md): how to ask AI for code, so it does not guess
