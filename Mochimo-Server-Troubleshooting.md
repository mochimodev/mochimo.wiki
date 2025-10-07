Typically, under perfect operating conditions, a Mochimo Node will automatically resynchronize with the network as necessary. However, depending on Network Stability, Machine Performance, or other factors not within a Node Operator's control, a Node may require manual intervention to get back online and in sync with the Network.

The following troubleshooting steps are ordered by likelihood of success, with the most common and simple fixes listed first. When troubleshooting an unrecognized or unknown issue, start with the steps at the top of the list, as they address the most frequently occurring issues and require the least effort to implement.

## Simple Resynchronization

On startup, the node is forced to re-acquire a quorum of Network Nodes on the same chain for resynchronization, and is typically done for any immediate synchronization related issues.

For unreasonable periods of Network Instability or extended periods of Network Maintenance, a Node may decide that the network chain has experienced an unsafe deviation from its locally held blockchain, requiring a manual restart from the operator as an acknowledgment that any problems have been addressed.

```sh
# For a Node running as a service, do
service mochimo restart
# Monitor startup logs with
journalctl -u mochimo -f
```

## Forced Resynchronization

Rarely, or when attempting a fresh startup during large Network Contention events, a Node may develop a configuration of unrecoverable state, resulting in a startup loop. The best course of action is to remove the elements that the Node tries to use for a faster resynchronization during startup, effectively forcing a fresh synchronization.

```sh
# For a Node running as a service

# Stop the service
service mochimo stop

# Remove problematic elements from data folder
cd /opt/mochimo/d # or the custom service directory
rm ledger.dat tfile.dat *.bc *.lck *.lst

# Start the service
service mochimo start
# Monitor startup logs with
journalctl -u mochimo -f
```

## Purged Resynchronization

Although only typically occurring on development servers, a Node can enter a corrupted blockchain state. This usually results in a Node that still communicates, but cannot validate its own corruption against the network chain. One may choose to start a fresh Node, or perform a data purge.

```sh
# For a Node running as a service

# Stop the service
service mochimo stop

# Remove problematic elements from data folder
cd /opt/mochimo/d # or the custom service directory
rm ledger.dat tfile.dat *.bc *.lck *.lst

# Remove validated blockchain elements
rm bc/*

# Start the service
service mochimo start
# Monitor startup logs with
journalctl -u mochimo -f
```

## Notes

- **Node Resynchronization** can last upwards of 20 minutes on Machines with lower performance or network connectivity.
- **Large Network Contention Events** have been known to last around 5-10 minutes as Nodes on the network reorganize their blockchains to the highest chain.