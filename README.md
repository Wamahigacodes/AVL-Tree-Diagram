#include <iostream>
#include <vector>
#include <string>
#include <algorithm>

// Definition of an AVL Tree Node
class AVLNode {
public:
    int key;
    int height;
    AVLNode* left;
    AVLNode* right;

    AVLNode(int k) : key(k), height(1), left(nullptr), right(nullptr) {}
};

// AVL Tree class containing operations and rotations
class AVLTree {
public:
    // Helper to get the height of a node (0 if null)
    int getHeight(AVLNode* node) {
        return node ? node->height : 0;
    }

    // Helper to calculate the balance factor (Left Height - Right Height)
    int getBalance(AVLNode* node) {
        return node ? getHeight(node->left) - getHeight(node->right) : 0;
    }

    // Right rotation around node y (LL Rotation)
    AVLNode* rightRotate(AVLNode* y) {
        AVLNode* x = y->left;
        AVLNode* T2 = x->right;

        // Perform rotation
        x->right = y;
        y->left = T2;

        // Update heights
        y->height = 1 + std::max(getHeight(y->left), getHeight(y->right));
        x->height = 1 + std::max(getHeight(x->left), getHeight(x->right));

        return x;
    }

    // Left rotation around node x (RR Rotation)
    AVLNode* leftRotate(AVLNode* x) {
        AVLNode* y = x->right;
        AVLNode* T2 = y->left;

        // Perform rotation
        y->left = x;
        x->right = T2;

        // Update heights
        x->height = 1 + std::max(getHeight(x->left), getHeight(x->right));
        y->height = 1 + std::max(getHeight(y->left), getHeight(y->right));

        return y;
    }

    // Insert a new key and restore balance
    AVLNode* insert(AVLNode* root, int key) {
        // Step 1: Standard BST insertion
        if (!root) {
            return new AVLNode(key);
        }

        if (key < root->key) {
            root->left = insert(root->left, key);
        } else if (key > root->key) {
            root->right = insert(root->right, key);
        } else {
            return root; // Duplicate keys are not allowed
        }

        // Step 2: Update height of this ancestor node
        root->height = 1 + std::max(getHeight(root->left), getHeight(root->right));

        // Step 3: Get balance factor to check if it became unbalanced
        int balance = getBalance(root);

        // Step 4: Rebalance if necessary

        // Case 1 - Left Left (LL)
        if (balance > 1 && key < root->left->key) {
            std::cout << "  -> Performing LL Rotation (Right Rotate) at node " << root->key << "\n";
            return rightRotate(root);
        }

        // Case 2 - Right Right (RR)
        if (balance < -1 && key > root->right->key) {
            std::cout << "  -> Performing RR Rotation (Left Rotate) at node " << root->key << "\n";
            return leftRotate(root);
        }

        // Case 3 - Left Right (LR)
        if (balance > 1 && key > root->left->key) {
            std::cout << "  -> Performing LR Rotation (Left Rotate " << root->left->key 
                      << ", then Right Rotate " << root->key << ")\n";
            root->left = leftRotate(root->left);
            return rightRotate(root);
        }

        // Case 4 - Right Left (RL)
        if (balance < -1 && key < root->right->key) {
            std::cout << "  -> Performing RL Rotation (Right Rotate " << root->right->key 
                      << ", then Left Rotate " << root->key << ")\n";
            root->right = rightRotate(root->right);
            return leftRotate(root);
        }

        return root;
    }

    // Prints a visual ASCII representation of the tree sideways
    void printTree(AVLNode* node, const std::string& prefix = "", bool isLeft = true) {
        if (!node) return;
        if (node->right) {
            printTree(node->right, prefix + (isLeft ? "│   " : "    "), false);
        }
        std::cout << prefix << (isLeft ? "└── " : "┌── ") 
                  << node->key << " (BF=" << getBalance(node) << ", h=" << node->height << ")\n";
        if (node->left) {
            printTree(node->left, prefix + (isLeft ? "    " : "│   "), true);
        }
    }

    // Inorder traversal: Left -> Root -> Right
    void inorder(AVLNode* node) {
        if (node) {
            inorder(node->left);
            std::cout << node->key << " ";
            inorder(node->right);
        }
    }

    // Clean up dynamically allocated memory
    void destroyTree(AVLNode* node) {
        if (!node) return;
        destroyTree(node->left);
        destroyTree(node->right);
        delete node;
    }
};

// --- Driver Program ---
int main() {
    AVLTree avl;
    AVLNode* root = nullptr;

    std::vector<int> initial_elements = {40, 30, 50, 20, 60, 35, 45, 46, 41, 70};

    std::cout << "=== Constructing Initial AVL Tree ===\n";
    for (int el : initial_elements) {
        root = avl.insert(root, el);
    }

    std::cout << "\nTree after inserting 10 elements:\n";
    avl.printTree(root);

    std::cout << "\nInorder traversal: ";
    avl.inorder(root);
    std::cout << "\n";

    std::cout << "\n=== Inserting Element 44 ===\n";
    root = avl.insert(root, 44);

    std::cout << "\nFinal Tree after inserting 44 and rebalancing:\n";
    avl.printTree(root);

    std::cout << "\nFinal Inorder traversal: ";
    avl.inorder(root);
    std::cout << "\n";

    // Clean up memory
    avl.destroyTree(root);

    return 0;
}
