# Days 2–3 — VPC
Public 10.0.1.0/24 (route 0.0.0.0/0 → IGW), private 10.0.2.0/24 (→ NAT, outbound only). Public/private = routing decision. SG stateful/allow-only/instance vs NACL stateless/allow+deny/subnet/ephemeral ports.
