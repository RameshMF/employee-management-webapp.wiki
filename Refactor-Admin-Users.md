# 1. Get Role
```java
    public static String getRole(){
        User user = getCurrentUser();
        Collection<GrantedAuthority> authorities = user.getAuthorities();
        for(GrantedAuthority authority: authorities){
            return authority.getAuthority();
        }
        return null;
    }
```
# Change posts handler method
```java
    // create handler method, GET request and return model and view
    @GetMapping("/admin/posts")
    public String posts(Model model){
        String role = SecurityUtils.getRole();
        List<PostDto> posts = null;
        if("ROLE_ADMIN".equals(role)){
            posts = postService.findAllPosts();
        }else{
            posts = postService.findPostsByUser();
        }
        model.addAttribute("posts", posts);
        return "/admin/posts";
    }
```
# Change comments handler method
```java
    // handler method to handle list comments request
    @GetMapping("/admin/posts/comments")
    public String postComments(Model model){
        String role = SecurityUtils.getRole();
        List<CommentDto> comments = null;
        if("ROLE_ADMIN".equals(role)){
            comments = commentService.findAllComments();
        }else{
            comments = commentService.findCommentsByPost();
        }
        model.addAttribute("comments", comments);
        return "admin/comments";
    }
```