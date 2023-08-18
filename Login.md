package Clases;

import com.mycompany.Testi.FormEmpleado;
import com.mysql.cj.xdevapi.PreparableStatement;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import javax.swing.JOptionPane;
import javax.swing.JPasswordField;
import javax.swing.JTextField;
import textiles.formMenuPrincipal;

public class CLogin {
    
    public void validaUsuario(JTextField usuario, JPasswordField contrasena){
        
        try {
            ResultSet rs= null;
            PreparedStatement ps=null;
            
            Clases.CConexion objetoConexion = new Clases.CConexion();
            
            String consulta="select * from Usuarios where Usuarios.ingresoUsuario = (?) and Usuarios.ingresoContrasena = (?);";
            ps = objetoConexion.estableceConexion().prepareStatement(consulta);
            
            String contra = String.valueOf(contrasena.getPassword());
            
            ps.setString(1, usuario.getText());
            ps.setString(2, contra);
            
            rs = ps.executeQuery();
            
            if (rs.next()) {
                
                JOptionPane.showMessageDialog(null, "El usuario es correcto");
                FormEmpleado objMenu = new FormEmpleado();
                objMenu.setVisible(true);
                
            }
            else{
                JOptionPane.showMessageDialog(null, "El usuario es incorrecto");
            }

        } catch (Exception e) {
            
            JOptionPane.showMessageDialog(null, "Error"+ e.toString());
        }   
    }
}
