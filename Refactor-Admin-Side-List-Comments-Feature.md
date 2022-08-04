In this lecture, we will refactor List Comments Feature.

Well, on a List Comments page, we have to show Logged in User post's comments.

Right now, Logged in user sees the other User post's comments as well.

On this page, Logged in User has to see a list of comments on his created blog posts.

Logged in User can delete comments from his created posts.

# CommentRepository
```java
package net.javaguides.springboot.repository;

import net.javaguides.springboot.entity.Comment;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;

public interface CommentRepository extends JpaRepository<Comment, Long> {
    @Query(value = "select c.* from comments c inner join posts p\n" +
            "where c.post_id = p.id and p.created_by =:userId", nativeQuery = true)
    List<Comment> findCommentsByPost(Long userId);
}
```
# CommentService
Add a new method:
```
    List<CommentDto> findCommentsByPost();
```
# CommentServiceImpl
```Java
    public List<CommentDto> findCommentsByPost() {
        String email = SecurityUtils.getCurrentUser().getUsername();
        User createdBy = userRepository.findByEmail(email);
        Long userId = createdBy.getId();
        List<Comment> comments = commentRepository.findCommentsByPost(userId);
        return comments.stream()
                .map(CommentMapper::mapToCommentDto)
                .collect(Collectors.toList());
    }
```
# Change PostController
In PostController call findCommentsByPost() method:
```
    // handler method to handle list comments request
    @GetMapping("/admin/posts/comments")
    public String postComments(Model model){
        List<CommentDto> comments = commentService.findCommentsByPost();
        model.addAttribute("comments", comments);
        return "admin/comments";
    }
```
# Test with different Users