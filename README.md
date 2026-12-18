<a href="https://mianharis.vercel.app/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./after-dark.png">
    <img src="./haris.png" width="100%" alt="Mian Muhammad Haris · Co-founder of Findversity and backend engineer">
  </picture>
</a>

<p align="center">
  <a href="https://mianharis.vercel.app/"><strong>Open my desktop ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://findversity.com/">Findversity</a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/mian-muhammad-haris-38b873432/">LinkedIn</a>
</p>

I’m Haris, a backend engineer in Lahore. I co-founded **[Findversity](https://findversity.com/)** to help students in Pakistan compare universities and make sense of admissions requirements.

One question keeps coming up in my work. **What if the request succeeded, but the reply got lost?**

## <img src="./folder.png" width="32" alt=""> Inside Findversity

An editor approves an admissions update. A worker sends it to a publishing API. Then the connection drops. A blind retry could publish the same story twice.

I built the publishing service in TypeScript using BullMQ and PostgreSQL. Here’s how I handle three cases that look deceptively similar.

| What the worker knows | What happens next |
| --- | --- |
| An editor verified the post is live | Skip delivery, even if the job still looks unfinished. |
| The destination confirmed a failure | Wait longer between retries and check the record again before sending. |
| The request timed out | Check the destination before deciding whether to retry. |

<details>
<summary><strong>What if two workers claim the last publishing slot?</strong></summary>

Suppose a channel allows eight posts in a rolling 24-hour window. Seven are live and one is waiting in the queue. Counting only live posts makes the channel look like it has room for one more.

I use PostgreSQL advisory locks to coordinate reservations and count pending jobs against the limit. Once the first worker reserves the slot, the next worker sees a full channel.

</details>

[Read the illustrated case study ↗](https://mianharis.vercel.app/Findversity.pdf)

## <img src="./terminal.png" width="32" alt=""> Delivery Check

I turned that timeout question into a small Python experiment. Change the delivery record in the **[interactive demo](https://mianharis.vercel.app/)** by opening the purple terminal, or [download the Python example and tests](https://mianharis.vercel.app/delivery-check.zip).

~~~console
$ python delivery.py timeout
check provider records before resending

$ python delivery.py timeout --safe-replay
retry after backoff
~~~

The second command assumes the provider guarantees that replaying the request cannot create a duplicate.

## <img src="./book.png" width="32" alt=""> Research memory

I kept forgetting why I’d ruled out a prospect when I switched research tools. I connected **50 prospect assessments and 135 project reviews** in a graph, then wrote a Python helper to retrieve similar decisions.

One example I like is an hourly rate with no estimate of the hours. The tool surfaces earlier cases where I left the total budget unknown until I understood the scope.

**Tools I use** · Python, TypeScript, Node.js, PostgreSQL, Redis, BullMQ, NetworkX and Graphify

## <img src="./mail.png" width="32" alt=""> Say hello

If you’ve ever had to figure out whether a job ran twice, I’d love to hear how you caught it. [Message me on LinkedIn ↗](https://www.linkedin.com/in/mian-muhammad-haris-38b873432/)
