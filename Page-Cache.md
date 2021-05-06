### Structure of the Page Cache: 
```
struct {
  struct cached_page pages[NPAGECACHE];
  int totalCount;
  struct spinlock lock;
} pagecache;
```
The global page cache structure is maintained to store all the cached pages. At max NPAGECACHE pages will be stored in the pagecache at a time, the variable is defined in pagecache.h and has value of 30. The structure also stores the index of the page that will be replaced and the page cache is synchronized using spinlock available in xv6. 

### Structure of the cached page in pagecache
```
struct cached_page {
  int dev;
  int inode_number;
  int offset;
  char *page;
  struct sleeplock lock;
};
```
The cached page stores the devide number, inode number, offset of the file which is used to find the page. page variable stores the content of the file which is kalloced in the `pagecacheinit()` function. The structure is synchronized using a sleeplock. 

### Important Functions:
- **`pagecacheinit()`**:\
This function is used to allocate the kernel memory for each page in the pagecache and to initialize the spinlock and sleeplock for pagecache and cached pages respectively. The function is called in the `main()` function of the kernel.

- **`findPage(uint inum, int offset, int dev)`**:\
The function returns the page in the pagecache based on the inode number, offset and device number of the file. The lock on the pagecache must be held before calling the findPage function. It returns 0 if the page is not present in the page cache

- **`getPage(struct inode *ip, int offset, int inum, int dev)`**:\
Tries to find the page in the pagecache, if absent allocates a new page and fills it with the file content and returns the found/allocated page, the returned page must be holding a sleeplock

- **`copyPage(struct inode *ip, int offset, int inum, int dev, char *dest, int size, int dest_offset)`**:\
Finds/Allocated page using the `getPage()` function, then copies the size bytes from the page at the destination address (dest + dest_offset) and releases the sleeplock on the page held in the getPage function  

