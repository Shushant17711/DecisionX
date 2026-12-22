# DecisionX

> This is the first version. Work continues in **[DecisionnX](https://github.com/Shushant17711/DecisionnX)**, which has a new interface, a test suite and a [live demo](https://shushant17711.github.io/DecisionnX/). Start there unless you want to see how it began.

DecisionX puts an idea in front of a panel of AI experts. Each one judges it separately, a critic always argues against it, and a final step merges their opinions into a Go, Caution or No-Go verdict with a score, a SWOT breakdown and an action plan.

![The dashboard, where you describe an idea](images/Dashboard_image.png)

![A verdict with each expert's card](images/Result_page.png)

## Run it

You need Python, Node.js and a free [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/Shushant17711/DecisionX.git
cd DecisionX
echo "gsk_your_key_here" > backend/groqapi
./start_dev.sh          # Windows: start_dev.bat
```

The interface opens on <http://localhost:3000>. `backend/nvidiaapi` and `backend/openrouterapi` can hold keys for fallback providers, one per line.

Two things to know about the start script: it force-closes whatever is already using ports 3000 and 8001, and the backend accepts connections from your whole network, so run it on one you trust.

## Where things are

- `backend/agents/`: choosing the panel, running the experts, writing the verdict
- `backend/parsers/`: reading uploaded files
- `frontend/`: the Next.js interface
- [`projectDetail.md`](projectDetail.md): the full design

The opinions come from language models, so treat them as questions to think about and not as professional advice.

Built by Shushant, Aditya and Lakshit. [MIT](LICENSE)
