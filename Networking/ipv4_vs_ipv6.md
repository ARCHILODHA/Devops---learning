# IPv4 vs IPv6

## What is IP?
Internet Protocol (IP) is responsible for addressing and routing packets between devices across networks.

## IPv4
IPv4 (Internet Protocol Version 4) uses a 32-bit address.

Example:
192.168.1.1

- Address size: 32 bits
- Address format: Decimal
- Total addresses: Approximately 4.3 billion
- Uses dotted decimal notation.

## IPv6
IPv6 (Internet Protocol Version 6) uses a 128-bit address.

Example:
2001:0db8:85a3::8a2e:0370:7334

- Address size: 128 bits
- Address format: Hexadecimal
- Provides an extremely large address space.
- Supports auto-configuration.

## Differences

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32-bit | 128-bit |
| Format | Decimal | Hexadecimal |
| Example | 192.168.1.1 | 2001:db8::1 |
| Header | Variable | Fixed base header |
| Broadcast | Supported | Not supported |
| Security | IPsec optional | IPsec supported |

## Check IP Address

Linux:
```bash
ip addr
