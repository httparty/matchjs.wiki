
### Use Case: A Search Bar

- Whenever you create a search bar, you have to think about concurrent requests. 
- With a Promise based implementation, the displayed result would be what the longest promise returns. RxJs can be used to avoid this problem.