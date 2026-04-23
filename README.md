// Vedika Patel - 240390107035

import java.util.Scanner;

interface Order {
    void placeOrder(String item, int qty);
    void cancelOrder(int orderId);
    void generateBill();
}

abstract class PartialOrder implements Order {
    String item;
    int qty;
    int orderId;

    public void placeOrder(String item, int qty) {
        this.item = item;
        this.qty = qty;
        this.orderId = (int)(Math.random() * 1000);
        System.out.println("Order placed successfully. Order ID: " + orderId);
    }
}

class FinalOrder extends PartialOrder {

    public void cancelOrder(int orderId) {
        if (this.orderId == orderId) {
            System.out.println("Order " + orderId + " cancelled");
        } else {
            System.out.println("Invalid Order ID");
        }
    }

    public void generateBill() {
        int price = 100;
        int total = qty * price;

        System.out.println("----- Bill -----");
        System.out.println("Order ID: " + orderId);
        System.out.println("Item: " + item);
        System.out.println("Quantity: " + qty);
        System.out.println("Total Amount: Rs. " + total);
    }
}

public class OrderDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        FinalOrder o = new FinalOrder();

        System.out.print("Enter item: ");
        String item = sc.nextLine();

        System.out.print("Enter quantity: ");
        int qty = sc.nextInt();

        o.placeOrder(item, qty);

        System.out.println("1. Generate Bill");
        System.out.println("2. Cancel Order");
        System.out.print("Enter choice: ");
        int choice = sc.nextInt();

        if (choice == 1) {
            o.generateBill();
        } else if (choice == 2) {
            System.out.print("Enter Order ID to cancel: ");
            int id = sc.nextInt();
            o.cancelOrder(id);
        } else {
            System.out.println("Invalid choice");
        }
    }
}

