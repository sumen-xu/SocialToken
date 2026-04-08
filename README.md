# SocialToken
BaseSocialToken.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.34;

contract BaseSocialToken {
    address public immutable owner;
    uint256 public nextPostId;
    uint256 public highlightFee = 0.0008 ether;
    uint256 public followFee = 0.001 ether;

    struct Post {
        uint256 id;
        address author;
        string content;
        uint256 timestamp;
        uint256 likes;
        uint256 commentsCount;
        bool isHighlighted;
    }

    struct Comment {
        address commenter;
        string content;
        uint256 timestamp;
    }

    struct UserProfile {
        string name;
        string bio;
        uint256 followersCount;
        uint256 followingCount;
        uint256 totalEarnings;
    }

    Post[] public allPosts;
    mapping(uint256 => Comment[]) public postComments;
    mapping(uint256 => mapping(address => bool)) public hasLiked;
    mapping(address => uint256[]) public userPosts;
    mapping(address => mapping(address => bool)) public isFollowing;
    mapping(address => UserProfile) public profiles;

    event PostCreated(uint256 indexed postId, address author, string content, bool highlighted);
    event Liked(uint256 indexed postId, address liker);
    event CommentAdded(uint256 indexed postId, address commenter, string content);
    event Followed(address indexed follower, address indexed followed);
    event Unfollowed(address indexed follower, address indexed followed);
    event Highlighted(uint256 indexed postId);
    event ProfileUpdated(address indexed user, string name, string bio);

    constructor() {
        owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this");
        _;
    }

    // Update or create user profile
    function updateProfile(string memory _name, string memory _bio) external {
        require(bytes(_name).length <= 50, "Name too long");
        require(bytes(_bio).length <= 200, "Bio too long");

        profiles[msg.sender] = UserProfile({
            name: _name,
            bio: _bio,
            followersCount: profiles[msg.sender].followersCount,
            followingCount: profiles[msg.sender].followingCount,
            totalEarnings: profiles[msg.sender].totalEarnings
        });

        emit ProfileUpdated(msg.sender, _name, _bio);
    }

    // Create a new post (free or paid highlight)
    function createPost(string memory _content, bool _highlight) external payable {
        require(bytes(_content).length > 0 && bytes(_content).length <= 500, "Content must be 1-500 chars");

        bool highlighted = _highlight && msg.value == highlightFee;

        allPosts.push(Post({
            id: nextPostId,
            author: msg.sender,
            content: _content,
            timestamp: block.timestamp,
            likes: 0,
            commentsCount: 0,
            isHighlighted: highlighted
        }));

        userPosts[msg.sender].push(nextPostId);

        emit PostCreated(nextPostId, msg.sender, _content, highlighted);
        nextPostId++;
    }

    // Like a post
    function likePost(uint256 _postId) external {
        require(_postId < allPosts.length, "Post does not exist");
        require(!hasLiked[_postId][msg.sender], "Already liked");

        hasLiked[_postId][msg.sender] = true;
        allPosts[_postId].likes++;

        emit Liked(_postId, msg.sender);
    }

    // Add comment to a post
    function addComment(uint256 _postId, string memory _comment) external {
        require(_postId < allPosts.length, "Post does not exist");
        require(bytes(_comment).length > 0 && bytes(_comment).length <= 300, "Comment must be 1-300 chars");

        postComments[_postId].push(Comment({
            commenter: msg.sender,
            content: _comment,
            timestamp: block.timestamp
        }));

        allPosts[_postId].commentsCount++;

        emit CommentAdded(_postId, msg.sender, _comment);
    }

    // Follow a user (paid)
    function follow(address _user) external payable {
        require(_user != msg.sender, "Cannot follow yourself");
        require(!isFollowing[msg.sender][_user], "Already following");

        require(msg.value == followFee, "Follow costs exactly 0.001 ETH");

        isFollowing[msg.sender][_user] = true;
        profiles[_user].followersCount++;
        profiles[msg.sender].followingCount++;

        // Send follow fee to the followed user
        payable(_user).transfer(msg.value);

        emit Followed(msg.sender, _user);
    }

    // Unfollow a user
    function unfollow(address _user) external {
        require(isFollowing[msg.sender][_user], "Not following");

        isFollowing[msg.sender][_user] = false;
        profiles[_user].followersCount--;
        profiles[msg.sender].followingCount--;

        emit Unfollowed(msg.sender, _user);
    }

    // Get latest posts
    function getLatestPosts(uint256 _count) external view returns (Post[] memory) {
        uint256 start = allPosts.length > _count ? allPosts.length - _count : 0;
        Post[] memory latest = new Post[](_count);
        for (uint i = 0; i < _count && start + i < allPosts.length; i++) {
            latest[i] = allPosts[start + i];
        }
        return latest;
    }

    // Get highlighted posts
    function getHighlightedPosts() external view returns (Post[] memory) {
        uint256 count = 0;
        for (uint i = 0; i < allPosts.length; i++) {
            if (allPosts[i].isHighlighted) count++;
        }
        Post[] memory highlighted = new Post[](count);
        uint256 index = 0;
        for (uint i = 0; i < allPosts.length; i++) {
            if (allPosts[i].isHighlighted) {
                highlighted[index] = allPosts[i];
                index++;
            }
        }
        return highlighted;
    }

    // Get user profile
    function getProfile(address _user) external view returns (UserProfile memory) {
        return profiles[_user];
    }

    // Withdraw contract balance (owner only)
    function withdraw() external onlyOwner {
        (bool sent, ) = payable(owner).call{value: address(this).balance}("");
        require(sent, "Failed to send Ether");
    }

    function getTotalPosts() external view returns (uint256) {
        return allPosts.length;
    }

    function getContractInfo() external pure returns (string memory) {
        return "BaseSocialToken - Post, like, comment, follow and build your on-chain social hub!";
    }
}
[block:44431639 txIndex:135]from: 0x9F7...9a5fCto: BaseSocialToken.(constructor)value: 0 weidata: 0x60a...20033logs: 0hash: 0xafe...5d5c6
[Verification] Contract deployed. 
Etherscan verification skipped: API key not provided.
