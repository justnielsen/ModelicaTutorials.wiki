In Modelica the concept of stream connectors can be a bit hard to get the head around. Here's an attempt to explain it.

# The code
Consider a heated pipe with no pressure loss. A thermo-hydraulic model doesn't get much simpler than this. Here's the code for the pipe and the stream connector:

```modelica
connector FluidPort
  flow Modelica.SIunits.MassFlowRate m_flow;
  Modelica.SIunits.Pressure p;
  stream Modelica.SIunits.SpecifikEnthalpy h_outflow;
end FluidPort

model HeatedPipe "Static model of a heated pipe"
  Modelica.Fluid.Interfaces.FluidPort_a a;
  Modelica.Fluid.Interfaces.FluidPort_b b;
  parameter Modelica.SIunits.HeatFlowRate Q = 10e3 "Supplied heat";
equation
  //mass balance
  a.m_flow + b.m_flow = 0;

  //momentum balance
  a.p = b.p;

  //energy balance
  a.m_flow*actualStream(a.h_outflow) + b.m_flow*actualStream(b.h_outflow) + Q = 0;
  a.h_outflow = b.h_outflow;
end HeatedPipe;
```

The two connectors `a` and `b` each contain three variables of which one is a `flow` variable. That means that the model `HeatedPipe` must provide exactly `∑variables − ∑inputs − ∑flow variables` = 6 - 0 - 2 = 4 equations.
