# govaw design notes

These design notes explain why govaw keeps its discount watch report sorted, small and free of runtime dependencies.

Goal: discount watch for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Splitting an amount three ways must place the leftover cent somewhere, so this case is handled explicitly.
