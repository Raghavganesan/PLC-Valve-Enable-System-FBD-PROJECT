<h1>Water Tank Pump Controller — PLC FBD + Ladder (Blinker)</h1>

  <p><em>Automatic/Manual pump control with pressure/level interlocks, emergency/overload safety, and visual lamp blinking.</em></p>


<h2>Overview</h2>
<p>
This project implements a <strong>pump-control main function block diagram (FBD)</strong> for a storage tank,
with both <strong>Automatic</strong> and <strong>Manual</strong> modes, hardware safety inputs (Emergency, Overload), and a
<strong>lamp blink</strong> indicator realized in <strong>Ladder logic</strong> via a reusable <code>BlinkerLadder</code> function block.
The controller enables a pump output based on <strong>level</strong> / <strong>pressure</strong> setpoints and operator commands,
while enforcing interlocks to protect equipment and process.
</p>

<p>
The logic is structured around an <strong>RS (Set/Reset)</strong> latch for the pump activation state,
sensor thresholds for <em>start/stop</em> decisions, and a <strong>TON</strong>-based blinker to drive a visual indicator
whenever the pump is running. The design is hardware-agnostic and can be adapted to most IEC 61131-3 runtime environments.
</p>

<h3>What You Get</h3>
<ul>
  <li><strong>Main FBD program</strong> managing modes, safety, and pump output.</li>
  <li><strong>BlinkerLadder</strong> function block (Ladder) using a <code>TON</code> timer for lamp blinking.</li>
  <li>Clean input/output interface for easy wiring into your I/O map or HMI/SCADA tags.</li>
</ul>

<h2>Control Philosophy</h2>

<ul>
  <li><strong>Modes</strong>:
    <ul>
      <li><strong>Manual</strong> (<code>AutomaticManuel = 0</code>): Operator starts/stops via <code>ManualStart</code>/<code>MotorSTOP</code>.</li>
      <li><strong>Automatic</strong> (<code>AutomaticManuel = 1</code>): Pump auto-starts (<code>AutoStart</code>) when <code>LevelSensor</code>/<code>PressureSensor</code> cross setpoints.</li>
    </ul>
  </li>
  <li><strong>Safety Interlocks</strong>:
    <ul>
      <li><code>Emgc</code> (Emergency) or <code>Overload</code> immediately de-energize <code>PumpOut</code> and reset the RS latch.</li>
      <li><code>MotorSTOP</code> provides a hard stop command in either mode.</li>
    </ul>
  </li>
  <li><strong>Process Criteria</strong>:
    <ul>
      <li><code>LevelSensor</code> vs <code>Level_Preset</code> (e.g., start when low, stop when high—depending on tank strategy).</li>
      <li><code>PressureSensor</code> vs <code>Pressure_Preset</code> (optional pressure-based permissive or cutoff).</li>
    </ul>
  </li>
  <li><strong>Operator Feedback</strong>:
    <ul>
      <li><code>PumpLampIndicator</code> blinks when the pump is ON (via <code>BlinkerLadder</code> with configurable <code>BlinkTime</code>).</li>
    </ul>
  </li>
</ul>
<h2>I/O & Variables</h2>

<table>
  <thead>
    <tr><th>Tag</th><th>Type</th><th>Direction</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>Valve1..Valve3</td><td>BOOL</td><td>IN</td><td>Auxiliary permissives/interlocks (optional usage per site)</td></tr>
    <tr><td>AutomaticManuel</td><td>BOOL</td><td>IN</td><td>0 = Manual, 1 = Automatic</td></tr>
    <tr><td>Emgc</td><td>BOOL</td><td>IN</td><td>Emergency stop input</td></tr>
    <tr><td>Overload</td><td>BOOL</td><td>IN</td><td>Motor protection trip</td></tr>
    <tr><td>ManualStart</td><td>BOOL</td><td>IN</td><td>Manual start command (momentary)</td></tr>
    <tr><td>AutoStart</td><td>BOOL</td><td>IN</td><td>Auto-start permissive (from level/pressure logic)</td></tr>
    <tr><td>MotorSTOP</td><td>BOOL</td><td>IN</td><td>Stop command (priority)</td></tr>
    <tr><td>PressureSensor</td><td>INT</td><td>IN</td><td>Measured line/tank pressure</td></tr>
    <tr><td>LevelSensor</td><td>INT</td><td>IN</td><td>Measured tank level</td></tr>
    <tr><td>Pressure_Preset</td><td>INT</td><td>IN</td><td>Target/limit pressure</td></tr>
    <tr><td>Level_Preset</td><td>INT</td><td>IN</td><td>Target/limit level</td></tr>
    <tr><td>PumpOut</td><td>BOOL</td><td>OUT</td><td>Final coil to pump starter/VFD run command</td></tr>
    <tr><td>PumpLampIndicator</td><td>BOOL</td><td>OUT</td><td>Front-panel/HMI lamp (blinking when running)</td></tr>
  </tbody>
</table>

<img width="1363" height="808" alt="image" src="https://github.com/user-attachments/assets/6066f592-cf9c-4196-8dfd-91c659b05b68" />


<p><em>Note:</em> The FBD network wires these signals:
<ol>
  <li>Build <strong>AutoStart</strong> from comparisons like <code>LevelSensor &lt;= Level_Preset</code> and other permissives.</li>
  <li>Drive <strong>RS.S</strong> with <strong>(ManualStart AND NOT AutomaticManuel)</strong> OR <strong>(AutoStart AND AutomaticManuel)</strong>.</li>
  <li>Drive <strong>RS.R</strong> with <strong>MotorSTOP OR Emgc OR Overload</strong>.</li>
  <li>Assign <strong>PumpOut := PumpActivateBlock.Q</strong>.</li>
  <li>Call <code>PumpIndicator(PumpOn := PumpOut, BlinkTime := T#500ms)</code> and wire <strong>PumpLampIndicator := PumpIndicator.LampOut</strong>.</li>
</ol>
</p>

<h2>Blinker Function Block (Ladder)</h2>

<p>The blinker toggles the lamp output at a configurable period using a <code>TON</code> timer. When the pump is ON,
the timer cycles to create a steady blink on the indicator.</p>



<h2>Logic Sequence</h2>
<ol>
  <li><strong>Safety Check</strong>: Any of <code>Emgc</code>, <code>Overload</code>, or <code>MotorSTOP</code> immediately resets the pump latch.</li>
  <li><strong>Mode Handling</strong>: 
    <ul>
      <li>Manual: <code>ManualStart</code> sets the latch; <code>MotorSTOP</code> resets.</li>
      <li>Automatic: Sensor comparisons build <code>AutoStart</code>; set/reset by level/pressure strategy.</li>
    </ul>
  </li>
  <li><strong>Output</strong>: <code>PumpOut</code> follows the RS latch (<code>Q</code>), subject to safety reset.</li>
  <li><strong>Indication</strong>: <code>PumpLampIndicator</code> blinks while <code>PumpOut</code> is active.</li>
</ol>


<h2>Extending the Logic</h2>
<ul>
  <li>Add <strong>High-High</strong> and <strong>Low-Low</strong> alarms for tank protection.</li>
  <li>Introduce <strong>debounce/median filters</strong> for noisy sensors (or moving average in ST).</li>
  <li>Implement <strong>restart delay</strong> to protect motors and stabilize process.</li>
  <li>Scale up to <strong>multi-pump</strong> duty/standby with runtime balancing and fault switchover.</li>
</ul>
