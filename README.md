TypeScript-এ interface এবং type—দুটোই object-এর কাঠামো (structure) ঠিক করতে ব্যবহৃত হয়। কিন্তু এদের কাজ এবং ক্ষমতা কিছু ক্ষেত্রে আলাদা।

 ১. Interface সহজে বাড়ানো (extend) যায়
interface User {
  name: string;
}
interface Admin extends User {
  role: string;
}

 ২. Type-ও extend করা যায়, তবে intersection ব্যবহার করে
type User = { name: string };
type Admin = User & { role: string };

 ৩. Interface বারবার লিখলে merge হয় (declaration merging)
interface Person {
  name: string;
}
interface Person {
  age: number;
}
// Person এখন: {name: string; age: number}

 ৪. Type কখনো merge হয় না
type Person = { name: string };
type Person = { age: number }; //  Error