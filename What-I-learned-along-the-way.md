# Lessons Learned in making JS Data Structures

As I develop and create this repository, I'd like to share what I've learned along the way. Rather than creating a new `/docs` directory or `/things-learned.md` file, I decided to utilize GitHub's wiki. As I learn things, as best as I can, I'll put them here 👨🏼‍💻. It could be beneficial to future me, or to anyone who comes across it. 😄 

### Tests
**Lesson: Ensure tests are in a test directory, or that the build script ignores `.test.ts` files**

In making the `SinglyLinkedList` class I was having trouble getting some tests to pass. I couldn't figure out what was going on, when I noticed I had 11 files changed but had only edited three.

I realized my `prepare` script was building and my regex was building my tests too. I could update the regex to ignore `.test.ts` files, but for the timebeing, moved the tests from inside their classes' respective directory into a `/tests` directory, to avoid build built into the `/lib` folder. Visually, I changed

> <table>
> <thead>
>   <tr>
>     <th>From</th>
>     <th>To</th>
>   </tr>
> </thead>
> <tbody>
> <tr>

> <td>
> <pre>
> /src
> - SinglyLinkedList
>   - SinglyLinkedList.test.ts
>   - ...
> </pre>
> </td>
> <td>
> <pre>
> /tests
>   - SinglyLinkedList.test.ts
> </pre>	
> </td>

> </tr>
> </tbody>
> </table>