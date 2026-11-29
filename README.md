<div align="center">

# Pufibara

### AI Engineering Agent for<br>Physical Systems Modeling and Simulation

<https://www.pufibara.com>

<img src="docs/assets/pufibara.png" alt="Pufibara — AI Agent for Physical Systems Modeling" width="300" />

### Pufibara outperforms Claude Code on the<br>Modelica Agent Workflow Benchmark

Higher pass rate &nbsp;·&nbsp; Fewer tokens &nbsp;·&nbsp; Faster runtime

<details>
<summary>View detailed benchmark results</summary>

*Benchmark snapshot as of August 17, 2026.*

See the [Modelica Agent Workflow Benchmark](https://github.com/wangzizhe/modelica-agent-workflow-benchmark) for details.

Each comparison uses the same LLM.

The benchmark covers three Modelica workflow families:

<table align="center">
<thead>
  <tr><th>Workflow</th><th>Task</th><th>Validation</th></tr>
</thead>
<tbody>
  <tr><td>Repair</td><td>Fix a broken model</td><td>Check + simulation</td></tr>
  <tr><td>Generation</td><td>Build a model from a task brief</td><td>Check + simulation + behavioral validation</td></tr>
  <tr><td>Tuning</td><td>Calibrate model parameters</td><td>Check + simulation + held-out validation</td></tr>
</tbody>
</table>

### Backend: DeepSeek v4 Flash

#### Model Repair

<table align="center">
<thead>
  <tr><th>Agent</th><th>Total</th><th>Easy</th><th>Medium</th><th>Hard</th><th>Pass rate</th><th>Tokens</th><th>Runtime</th></tr>
</thead>
<tbody>
  <tr><td><strong>Pufibara</strong></td><td><strong>130/132</strong></td><td>21/21</td><td>56/56</td><td>53/55</td><td><strong>98.48%</strong></td><td><strong>39.8M</strong></td><td><strong>4.07h</strong></td></tr>
  <tr><td>Claude Code</td><td>124/132</td><td>21/21</td><td>56/56</td><td>47/55</td><td>93.94%</td><td>227M</td><td>9.78h</td></tr>
</tbody>
</table>

Pufibara vs Claude Code: **Pass rate ↑ 4.8% · Tokens ↓ 82.5% · Runtime ↓ 58.4%**

#### Model Generation

<table align="center">
<thead>
  <tr><th>Agent</th><th>Total</th><th>Easy</th><th>Medium</th><th>Hard</th><th>Pass rate</th><th>Tokens</th><th>Runtime</th></tr>
</thead>
<tbody>
  <tr><td><strong>Pufibara</strong></td><td><strong>35/50</strong></td><td>2/2</td><td>10/10</td><td>23/38</td><td><strong>70.00%</strong></td><td><strong>17.0M</strong></td><td><strong>2.34h</strong></td></tr>
  <tr><td>Claude Code</td><td>27/50</td><td>2/2</td><td>10/10</td><td>15/38</td><td>54.00%</td><td>81.1M</td><td>2.49h</td></tr>
</tbody>
</table>

Pufibara vs Claude Code: **Pass rate ↑ 29.6% · Tokens ↓ 79.0% · Runtime ↓ 6.1%**

#### Model Tuning

<table align="center">
<thead>
  <tr><th>Agent</th><th>Total</th><th>Easy</th><th>Medium</th><th>Hard</th><th>Pass rate</th><th>Tokens</th><th>Runtime</th></tr>
</thead>
<tbody>
  <tr><td><strong>Pufibara</strong></td><td><strong>37/50</strong></td><td>4/4</td><td>24/24</td><td>9/22</td><td><strong>74.00%</strong></td><td><strong>22.9M</strong></td><td><strong>3.56h</strong></td></tr>
  <tr><td>Claude Code</td><td>34/50</td><td>4/4</td><td>23/24</td><td>7/22</td><td>68.00%</td><td>111.6M</td><td>6.96h</td></tr>
</tbody>
</table>

Pufibara vs Claude Code: **Pass rate ↑ 8.8% · Tokens ↓ 79.5% · Runtime ↓ 48.8%**

### Backend: Claude Sonnet 5

#### Model Repair

<table align="center">
<thead>
  <tr><th>Agent</th><th>Total</th><th>Easy</th><th>Medium</th><th>Hard</th><th>Pass rate</th><th>Tokens</th><th>Runtime</th></tr>
</thead>
<tbody>
  <tr><td><strong>Pufibara</strong></td><td><strong>131/132</strong></td><td>21/21</td><td>56/56</td><td>54/55</td><td><strong>99.24%</strong></td><td><strong>36.2M</strong></td><td><strong>3.68h</strong></td></tr>
  <tr><td>Claude Code</td><td>125/132</td><td>21/21</td><td>56/56</td><td>48/55</td><td>94.70%</td><td>177.7M</td><td>8.76h</td></tr>
</tbody>
</table>

Pufibara vs Claude Code: **Pass rate ↑ 4.8% · Tokens ↓ 79.6% · Runtime ↓ 58.1%**

#### Model Generation

<table align="center">
<thead>
  <tr><th>Agent</th><th>Total</th><th>Easy</th><th>Medium</th><th>Hard</th><th>Pass rate</th><th>Tokens</th><th>Runtime</th></tr>
</thead>
<tbody>
  <tr><td><strong>Pufibara</strong></td><td><strong>32/50</strong></td><td>2/2</td><td>10/10</td><td>20/38</td><td><strong>64.00%</strong></td><td><strong>13.6M</strong></td><td><strong>2.73h</strong></td></tr>
  <tr><td>Claude Code</td><td>26/50</td><td>2/2</td><td>10/10</td><td>14/38</td><td>52.00%</td><td>77.1M</td><td>2.91h</td></tr>
</tbody>
</table>

Pufibara vs Claude Code: **Pass rate ↑ 23.1% · Tokens ↓ 82.4% · Runtime ↓ 6.3%**

#### Model Tuning

<table align="center">
<thead>
  <tr><th>Agent</th><th>Total</th><th>Easy</th><th>Medium</th><th>Hard</th><th>Pass rate</th><th>Tokens</th><th>Runtime</th></tr>
</thead>
<tbody>
  <tr><td><strong>Pufibara</strong></td><td><strong>39/50</strong></td><td>4/4</td><td>24/24</td><td>11/22</td><td><strong>78.00%</strong></td><td><strong>20.5M</strong></td><td><strong>3.17h</strong></td></tr>
  <tr><td>Claude Code</td><td>36/50</td><td>4/4</td><td>24/24</td><td>8/22</td><td>72.00%</td><td>86.7M</td><td>6.15h</td></tr>
</tbody>
</table>

Pufibara vs Claude Code: **Pass rate ↑ 8.3% · Tokens ↓ 76.4% · Runtime ↓ 48.4%**

Pufibara achieved a **90%–93% prompt-cache hit rate** across these benchmark runs.

</details>

### Citation
Beyond Executable Models:<br>The Pufibara Agent Harness and<br>the Modelica Agent Workflow Benchmark<br>for Physical System Modeling

https://arxiv.org/abs/2608.23653

</div>
